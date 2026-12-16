# Level 2

## Table of Contents: Usability Testing

- [Usability Testing Tools](#usability-testing-tools)
- [Usability Test Design and Preparation](#usability-test-design-and-preparation)
- [Heuristic Evaluation](#heuristic-evaluation)
- [Cognitive Walkthrough](#cognitive-walkthrough)
- [Navigation and Information Architecture](#navigation-and-information-architecture)
- [Content, Layout, and Visual Hierarchy](#content-layout-and-visual-hierarchy)
- [Forms and Data Entry](#forms-and-data-entry)
- [Search, Filtering, and Sorting](#search-filtering-and-sorting)
- [Interaction Controls and Feedback](#interaction-controls-and-feedback)
- [Error Prevention, Recovery, and User Assistance](#error-prevention-recovery-and-user-assistance)
- [Usability Testing of Complete User Processes](#usability-testing-of-complete-user-processes)
- [Usability Failure Investigation and Evaluation](#usability-failure-investigation-and-evaluation)

**Usability Testing Level 2** focuses on practical usability evaluation performed by software testers. We examine how to prepare representative tasks, apply inspection techniques, evaluate individual interaction mechanisms and complete user processes, and investigate findings against applicable requirements. We begin with the tools that support these activities.

## Usability Testing Tools

Usability inspection can be performed directly on an implemented interface, interactive prototype, or design representation. Tools should support the evaluation objective rather than determine the evaluation approach. For heuristic evaluation and cognitive walkthrough, the principal requirements are access to the relevant interface states, representative test data, and a means of recording observations.

| Tool category               | Practical application                                                              | Examples                              |
| --------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------- |
| Design and prototype tools  | Inspect proposed layouts, navigation structures, and interaction flows.            | Figma, Penpot                         |
| Interaction recording tools | Capture interaction sequences and observable interface behavior for investigation. | OBS Studio, built-in screen recording |
| Test documentation tools    | Maintain evaluation criteria, findings, evidence, and traceability.                | Existing project test work products   |

When evaluating prototypes, testers should identify which interactions are implemented or simulated because incomplete functionality may limit the conclusions that can be drawn. Recordings can help reproduce problems involving transitions, temporary feedback, or changes in interface state, but should exclude unnecessary personal or sensitive information. Tool selection should account for the evaluated product, representative interaction conditions, evidence requirements, access restrictions, and the effort required to collect and maintain evidence.

Specialized platforms for participant studies, card sorting, tree testing, behavioral analytics, comparative experiments, and eye tracking are addressed in [Usability Testing Level 3](../3_level/3_usability_testing.md). Their evidence complements inspection findings but requires additional evaluation design and interpretation. The selection of tools for practical inspection begins with establishing the evaluation scope and preparing representative tasks.

## Usability Test Design and Preparation

Usability test design and preparation translate requirements, evaluation objectives, and identified risks into practical evaluation activities. Building on [Usability Requirements, Scope, and Coverage](../1_level/1_usability_testing.md#usability-requirements-scope-and-coverage), preparation establishes which interactions will be evaluated, under what conditions, and what evidence is needed to assess their quality. Unlike checks concerned solely with system behavior, usability evaluation may require observation of action discovery, task performance, and perceived usability.

The evaluation basis determines which criteria can be applied and how findings should be interpreted. Failure to satisfy an approved requirement can establish a requirement violation, whereas deviation from a heuristic generally warrants investigation rather than automatically establishing a usability problem.

| Evaluation basis            | Application in usability test design                                             |
| --------------------------- | -------------------------------------------------------------------------------- |
| Usability requirements      | Derive checks and measurements for explicitly required usability outcomes.       |
| Acceptance criteria         | Establish expected interaction behavior and acceptable task outcomes.            |
| Business requirements       | Identify important user goals and business processes.                            |
| Interaction specifications  | Evaluate intended navigation, control behavior, feedback, and interaction flows. |
| Design systems              | Evaluate consistency with established interface components and conventions.      |
| Usability heuristics        | Identify potential interaction problems through systematic inspection.           |
| Interaction principles      | Establish broader criteria for evaluating interaction quality.                   |
| User research findings      | Identify representative user needs, expectations, and interaction difficulties.  |
| Previous evaluation results | Target previously identified usability problems and areas requiring improvement. |

Usability requirements should be examined to determine whether they provide a sufficiently clear basis for evaluation. Requirements such as *the application shall be intuitive* or *the purchasing process shall be easy to use* express intended quality but do not independently establish how satisfaction will be determined. Where necessary, testers should collaborate with relevant stakeholders to clarify the intended users, interaction conditions, tasks, and acceptable outcomes. The refinement of quality requirements into measurable evaluation criteria is discussed in [Quality Requirements and Quality Attribute Scenarios](../../../quality_models_and_characteristics/2_level/2_quality_models_and_characteristics.md#quality-requirements-and-quality-attribute-scenarios).

!!! example "Establishing Usability Evaluation Criteria"

    An online shopping application specifies that customers should be able to complete the purchasing process easily. To establish a practical evaluation basis, the team identifies first-time customers as a relevant user group and defines a representative purchasing task involving product selection, delivery information entry, and payment. The evaluation criteria may include successful task completion without assistance, an acceptable task completion time, and a predefined perceived task difficulty rating.

Representative user profiles should be derived from available requirements, user research, stakeholder information, and usage evidence, with unsupported assumptions documented. These profiles guide the perspective adopted during inspection and the selection of participants for user-based evaluation. The following characteristics help determine which differences between users are relevant to the selected tasks.

| User characteristic      | Consideration during test preparation                                          |
| ------------------------ | ------------------------------------------------------------------------------ |
| Product familiarity      | Determine whether evaluation should represent first-time or returning users.   |
| Domain knowledge         | Consider familiarity with terminology, concepts, and business processes.       |
| Technical experience     | Consider the expected ability to operate digital interfaces.                   |
| User role                | Identify differences in responsibilities, permissions, and intended tasks.     |
| Usage frequency          | Consider whether interaction is occasional, regular, or intensive.             |
| Language proficiency     | Consider the ability to understand interface terminology and instructions.     |
| Interaction expectations | Identify established conventions and relevant previous product experience.     |
| Accessibility needs      | Consider relevant interaction needs and applicable accessibility requirements. |

User profiles must be considered together with the context of use. For example, purchasing products on a desktop computer at home may involve different interaction conditions from purchasing on a mobile device while travelling. Usability evaluation can examine the interaction experienced by users with disabilities, but successful task outcomes do not establish accessibility conformance, which is addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md). Select context factors that are relevant to the intended activities.

| Context factor         | Representative evaluation conditions                                |
| ---------------------- | ------------------------------------------------------------------- |
| Interaction device     | Desktop computer, laptop, tablet, or mobile device.                 |
| Physical environment   | Quiet workspace, public environment, or mobile usage conditions.    |
| Available time         | Unrestricted interaction or representative time constraints.        |
| Usage circumstances    | Continuous, interrupted, occasional, or repeated interaction.       |
| Available assistance   | Independent interaction or access to normally available assistance. |
| Interaction resources  | Available information, supporting materials, and input mechanisms.  |
| Organizational context | Personal activities, workplace procedures, or collaborative tasks.  |

When differences between devices, environments, or user groups are relevant to the evaluation objective, deliberately represent them in the evaluation design. Otherwise, maintain consistent conditions to reduce the influence of unrelated factors. Within these conditions, task scenarios translate user goals into activities suitable for inspection or participant sessions. Avoid prescribing interaction steps when evaluating discoverability, learnability, or independent completion, although predefined steps may be appropriate when evaluating a particular control or procedure.

| Task scenario element  | Purpose                                                                    |
| ---------------------- | -------------------------------------------------------------------------- |
| Scenario identifier    | Provide a reference for execution, evidence collection, and traceability.  |
| User profile           | Identify the intended user characteristics relevant to the activity.       |
| User goal              | Describe what the user intends to accomplish.                              |
| Starting conditions    | Establish the initial interface state and relevant circumstances.          |
| Task description       | Present the activity without unnecessarily revealing the interaction path. |
| Supporting information | Provide information required to perform the activity.                      |
| Completion criteria    | Establish how successful achievement of the user goal will be determined.  |
| Evaluation criteria    | Identify the interaction properties and outcomes to be assessed.           |
| Evidence requirements  | Establish the observations and measurements to be collected.               |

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

    Product categories, search, and filtering are alternative paths rather than mandatory steps. Any path that satisfies the completion criteria is acceptable.

Evaluation criteria determine what evidence is sufficient to assess the intended interaction. Inspection can identify potentially unclear labels, for example, but establishing whether a specified proportion of first-time users complete a task independently requires participant evidence.

| Evaluation criterion type | Representative criterion                                                         | Suitable evidence                                            |
| ------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Interaction behavior      | The selected filtering conditions remain identifiable after results are updated. | Direct inspection and interaction observation.               |
| Information comprehension | Users can distinguish the total payable amount from individual product prices.   | Participant responses, supported by inspection.              |
| Discoverability           | Intended users can locate the functionality required to complete a task.         | Participant observation, supported by cognitive walkthrough. |
| Effectiveness             | At least 90% of representative participants complete the specified task.         | Recorded task outcomes.                                      |
| Efficiency                | Median task completion time does not exceed an agreed threshold.                 | Task duration measurements.                                  |
| Error recovery            | Users can identify and correct invalid delivery information.                     | Observed recovery attempts, supported by inspection.         |
| Perceived usability       | The evaluated interface achieves an agreed perceived usability score.            | Responses to an appropriate questionnaire.                   |

The numerical criteria above are illustrative rather than universal acceptance thresholds. Agree on thresholds appropriate to the intended users, tasks, conditions, and requirements, and select techniques capable of providing the necessary evidence. As discussed in [Usability Evaluation Approaches](../1_level/1_usability_testing.md#usability-evaluation-approaches), complementary techniques can be combined where a single approach cannot answer the evaluation question.

| Evaluation objective                          | Suitable evaluation technique or approach              |
| --------------------------------------------- | ------------------------------------------------------ |
| Evaluate predefined interaction requirements  | Checklist-based usability testing.                     |
| Identify deviations from usability principles | Heuristic evaluation.                                  |
| Investigate action discovery and learnability | Cognitive walkthrough.                                 |
| Evaluate consistency across interfaces        | Consistency inspection and checklist-based testing.    |
| Observe difficulties during task execution    | User-based usability testing.                          |
| Measure task effectiveness and efficiency     | User-based testing with task performance measurements. |
| Collect perceived usability evidence          | User-based evaluation supported by questionnaires.     |
| Investigate interaction patterns during use   | Behavioral and product analytics.                      |
| Compare alternative interaction designs       | Comparative usability evaluation.                      |

**Checklist-based usability testing** applies the principles of [Test Design Fundamentals](../../../../software_testing/test_case_design/test_design_fundamentals/test_design_fundamentals.md) to usability evaluation. It translates the evaluation basis into structured checks applicable to the selected interfaces and processes. Adapt general checks to the interaction context and express them in terms of observable properties or outcomes rather than personal design preferences. For example, applied filters should remain identifiable without requiring a particular color or position unless specified by an applicable requirement. Maintain the checks in the **Test Checklist** worksheet of the **Test Analysis, Design and Implementation** workbook, with references to the evaluation basis and any additional procedures needed to collect participant evidence or measurements.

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

    During inspection, record the observed behavior and any uncertainty about how intended users would interpret the controls. Checks requiring evidence of actual user understanding or efficiency should be complemented by suitable participant tasks.

The evaluation environment must support the selected tasks and interaction conditions. Identify prototype limitations before execution because simulated responses and incomplete navigation may affect the interpretation of findings. Prepare the following resources according to the evaluation design.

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

For repeated tasks or participant sessions, restore the initial state and test data where necessary. Previously entered search terms, saved addresses, shopping cart contents, and completed onboarding may otherwise influence the experience of a first-time customer, although these conditions may be deliberately retained for returning users. Configure evidence collection alongside this preparation so that screenshots, observations, recordings, task outcomes, and questionnaire responses can be associated with the relevant scenario and criteria. Detailed procedures for participant studies and usability measurement are addressed in [Usability Testing Level 3](../3_level/3_usability_testing.md).

To establish practical coverage, select representative combinations of the dimensions introduced in Level 1 rather than attempting to evaluate every possible combination. The following considerations guide the selection of evaluation activities.

| Coverage dimension    | Representative coverage consideration                                  |
| --------------------- | ---------------------------------------------------------------------- |
| Interface coverage    | Relevant pages, screens, components, and interaction states.           |
| Feature coverage      | Functionality supporting intended user activities.                     |
| Task coverage         | Representative activities performed to achieve user goals.             |
| Process coverage      | Complete user processes and transitions between their stages.          |
| User profile coverage | User groups with meaningfully different interaction characteristics.   |
| Context coverage      | Representative devices, environments, and usage circumstances.         |
| Usability coverage    | Relevant interaction characteristics and usability outcomes.           |
| Requirement coverage  | Applicable usability requirements and established evaluation criteria. |
| Risk coverage         | Areas associated with significant potential usability problems.        |

!!! example "Selecting Representative Usability Evaluation Coverage"

    An online shopping application supports product discovery, purchasing, order management, and customer account activities. The evaluation team identifies purchasing as a high-priority process because interaction difficulties may prevent customers from achieving their primary goal. Product discovery is evaluated for first-time customers using desktop and mobile interfaces, while the purchasing process is evaluated for both first-time and returning customers because saved delivery information may substantially change the interaction. Order management is additionally evaluated for returning customers who need to locate previous purchases and initiate permitted return activities.

    | User activity     | Representative user profile | Interaction condition | Primary evaluation focus                          |
    | ----------------- | --------------------------- | --------------------- | ------------------------------------------------- |
    | Product discovery | First-time customer         | Desktop interface     | Navigation and information discoverability.       |
    | Product discovery | First-time customer         | Mobile interface      | Search, filtering, and information presentation.  |
    | Purchasing        | First-time customer         | Mobile interface      | Independent task completion and error recovery.   |
    | Purchasing        | Returning customer          | Desktop interface     | Interaction efficiency and saved information.     |
    | Order management  | Returning customer          | Desktop interface     | Information retrieval and action discoverability. |

    The selected combinations represent targeted rather than exhaustive coverage.

The principles established in [Risk Management](../../../../software_testing/test_managment/risk_management/risk_management.md) support usability evaluation prioritization. Risk-based prioritization determines which combinations warrant greater evaluation depth. Payment, irreversible actions, and essential business processes may deserve particular attention because unsuccessful interaction can have significant consequences. Use the following considerations to guide prioritization.

| Risk consideration     | Implication for evaluation prioritization                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| Task importance        | Prioritize activities essential to intended user goals.                                        |
| Interaction complexity | Examine activities involving multiple decisions, dependencies, or stages.                      |
| Usage frequency        | Consider the cumulative effect of difficulties in frequently performed tasks.                  |
| User familiarity       | Prioritize interactions that must support unfamiliar or occasional users.                      |
| Consequences of errors | Examine activities where incorrect interaction may cause significant harm or loss.             |
| Recovery opportunities | Prioritize activities where users may have difficulty correcting mistakes.                     |
| Previous findings      | Reevaluate areas associated with known or recurring usability problems.                        |
| Interface changes      | Examine redesigned components and processes that may disrupt established interaction patterns. |

The resulting evaluation scope, selected techniques, representative tasks, prepared checks, and evidence requirements should be incorporated into the relevant testing work products. Existing test documentation should be extended or adapted where necessary rather than introducing separate usability-specific work products without a practical need.

| Work product                             | Application in usability test design and preparation                                 |
| ---------------------------------------- | ------------------------------------------------------------------------------------ |
| Test Strategy                            | Establish the overall usability evaluation approach and supporting principles.       |
| Test Plan                                | Define the evaluation scope, activities, resources, responsibilities, and schedule.  |
| Risk Register                            | Record and assess usability risks that influence evaluation priorities.              |
| Test Analysis, Design and Implementation | Maintain evaluation conditions, task scenarios, checklists, and preparation details. |
| Requirements Traceability Matrix         | Establish relationships between usability requirements and evaluation activities.    |
| Test Coverage Matrix                     | Represent planned coverage across relevant interfaces, tasks, and user profiles.     |

The prepared evaluation activities should be reviewed to determine whether the selected techniques, scenarios, criteria, and interaction conditions can provide the evidence required by the evaluation objectives. Where uncertainty remains concerning requirements, representative users, or the evaluated context, these limitations should be clarified or documented before execution. For inspection-based evaluation, this preparation provides a foundation for applying structured usability checks and more systematic inspection techniques, beginning with heuristic evaluation.

## Heuristic Evaluation

Heuristic evaluation is an inspection-based usability evaluation technique in which evaluators examine an interface against established usability principles to identify potential interaction problems. Building on [Nielsen's Usability Heuristics](../1_level/1_usability_testing.md#nielsens-usability-heuristics), its practical application involves examining interface elements, interaction behavior, system responses, and complete user activities to determine whether the implemented design supports intended user goals. Although Nielsen's heuristics provide a widely used evaluation basis, other established interaction principles and product-specific guidelines may be incorporated where relevant to the evaluation objectives.

Heuristic evaluation can be performed on design representations, interactive prototypes, and implemented software, provided that the available functionality supports the intended evaluation activities. Evaluators should consider the intended user profiles, context of use, and representative task scenarios established during usability test design and preparation rather than assess the interface solely according to personal preferences. The following activities provide a systematic approach to conducting heuristic evaluation.

| Evaluation activity           | Practical application                                                                     |
| ----------------------------- | ----------------------------------------------------------------------------------------- |
| Establish evaluation scope    | Identify the interfaces, interaction states, features, and processes to be examined.      |
| Select applicable heuristics  | Determine which usability principles are relevant to the evaluated interactions.          |
| Explore the interface         | Examine the overall information structure, available actions, and interaction flow.       |
| Perform representative tasks  | Interact with the interface while attempting to achieve intended user goals.              |
| Examine interaction states    | Evaluate normal, alternative, intermediate, and erroneous interaction conditions.         |
| Identify usability problems   | Record observed interface properties or behavior that may introduce difficulties.         |
| Associate relevant heuristics | Identify the usability principles related to each observed problem.                       |
| Assess potential impact       | Consider how the problem may affect intended users and their activities.                  |
| Consolidate findings          | Combine related observations and distinguish individual problems from recurring patterns. |

An initial exploration helps evaluators understand the interface structure and available functionality before examining specific interactions in greater detail. During task execution, evaluators should consider whether users can recognize available actions, understand presented information, anticipate interaction outcomes, interpret system responses, and recover from unintended actions. Evaluation should extend beyond the initial presentation of an interface because usability problems may become apparent only after an action changes the system state, produces an unexpected result, or requires the user to make another decision.

The following checks demonstrate how Nielsen's heuristics can be translated into practical evaluation activities. They are representative rather than exhaustive and should be adapted to the evaluated interface, intended tasks, and applicable requirements.

| Usability heuristic                                     | Representative evaluation checks                                                                                  |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Visibility of system status                             | Examine whether loading, processing, completion, and changes in system state are communicated.                    |
| Match between system and the real world                 | Examine whether terminology, information organization, and interaction sequences correspond to user expectations. |
| User control and freedom                                | Examine whether users can cancel, reverse, modify, or leave interactions where appropriate.                       |
| Consistency and standards                               | Examine whether terminology, controls, presentation, and behavior follow established conventions.                 |
| Error prevention                                        | Examine whether the interface helps users avoid invalid, unintended, or consequential actions.                    |
| Recognition rather than recall                          | Examine whether relevant information and available actions remain identifiable when needed.                       |
| Flexibility and efficiency of use                       | Examine whether interaction mechanisms accommodate different experience levels and avoid unnecessary effort.      |
| Aesthetic and minimalist design                         | Examine whether presented information supports the intended activity without unnecessary distraction.             |
| Help users recognize, diagnose, and recover from errors | Examine whether error feedback communicates the problem and supports appropriate corrective action.               |
| Help and documentation                                  | Examine whether relevant assistance is available, understandable, and appropriate to the user's activity.         |

These checks can be maintained in the **Test Checklist** worksheet of the **Test Analysis, Design and Implementation** workbook and supplemented with checks derived from specific usability requirements and interaction risks. However, heuristic evaluation should not be restricted to executing predefined checks because unexpected problems may emerge through exploratory interaction. Evaluators should therefore use the heuristics as guidance for investigating interaction quality while remaining attentive to difficulties that are not explicitly represented in the prepared checklist.

!!! example "Heuristic Evaluation of a Shopping Cart"

    An online shopping application allows customers to review selected products, modify quantities, remove products, and proceed to checkout. The evaluator examines these interactions against applicable usability heuristics and identifies the following potential problems.

    | Observed behavior                                                                                   | Related usability heuristic                             | Potential usability impact                                                                 |
    | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
    | Updating a product quantity produces no visible feedback while the total is recalculated.           | Visibility of system status                             | Customers may repeat the action because its processing state is unclear.                   |
    | Product removal takes effect immediately without an available recovery mechanism.                   | User control and freedom                                | Customers may need to locate and add unintentionally removed products again.               |
    | The same quantity adjustment mechanism behaves differently on the product and cart pages.           | Consistency and standards                               | Customers may apply previously learned interaction patterns incorrectly.                   |
    | The cart accepts a quantity exceeding available stock and reports the problem only during checkout. | Error prevention                                        | Customers may need to interrupt checkout to correct the selected quantity.                 |
    | An unavailable product is identified using the message `ERR_104`.                                   | Help users recognize, diagnose, and recover from errors | Customers may not understand why purchasing cannot continue or how to resolve the problem. |

    Although these observations indicate potential usability problems, their significance depends on the surrounding interaction conditions. Immediate product removal, for example, may be acceptable when recovery is straightforward and the consequences are limited, whereas the absence of a recovery mechanism becomes more significant when reconstructing the previous cart contents requires considerable effort.

An observed usability problem may relate to more than one heuristic because the principles address complementary aspects of interaction quality. An error message that uses unfamiliar technical terminology and provides no corrective guidance may relate both to the match between the system and the real world and to error recognition and recovery. Rather than recording separate findings for each applicable heuristic, evaluators should document the underlying interaction problem and associate it with the relevant principles. Conversely, recurring deviations from the same heuristic should not automatically be combined when they arise from different interface behavior or require different corrective actions.

Heuristic evaluation should distinguish observable interface properties from their anticipated effects on users. An evaluator can establish that a processing indicator is absent, that an action cannot be reversed, or that terminology differs between related interfaces, but the resulting confusion, interaction effort, or task abandonment remains an anticipated consequence unless supported by additional evidence. Findings should therefore describe the observed condition, the relevant evaluation basis, and the potential impact without presenting predicted user behavior as an established outcome.

| Finding element       | Information to record                                                       |
| --------------------- | --------------------------------------------------------------------------- |
| Interface reference   | The affected page, component, feature, or interaction state.                |
| Interaction context   | The user activity and conditions under which the problem was identified.    |
| Observed condition    | The interface property or behavior identified during evaluation.            |
| Evaluation basis      | The relevant heuristic, requirement, or established interaction principle.  |
| Potential user impact | The anticipated difficulty or consequence associated with the observation.  |
| Supporting evidence   | Screenshots, recordings, interaction steps, or other relevant observations. |
| Preliminary severity  | An assessment of the potential significance of the identified problem.      |

Where several evaluators participate, independent evaluation can help identify problems that might otherwise be overlooked because evaluators differ in experience, domain knowledge, and interpretation of interaction principles. Their findings should be consolidated after the individual evaluations to resolve duplicate observations, examine differences in interpretation, and establish a consistent assessment of the identified problems. Agreement between evaluators can strengthen confidence in an observation, but it does not independently establish how frequently representative users will experience the problem.

The preliminary severity of heuristic findings should reflect the importance of the affected activity, the anticipated frequency and consequences of interaction difficulties, and the opportunities available for recovery. A deviation affecting a rarely used optional feature may have limited significance, whereas a similar deviation within a frequently performed or essential activity may require greater attention. Severity should not be determined solely by the number of violated heuristics because several principles may describe the same underlying problem without increasing its practical impact. Detailed investigation, classification, severity assessment, and documentation of usability findings are addressed in [Usability Failure Investigation and Evaluation](#usability-failure-investigation-and-evaluation).

Heuristic evaluation provides an efficient means of identifying potential usability problems without requiring representative participants for every evaluation activity. Its findings can support early design improvements, guide more focused inspection, and identify areas requiring user-based evaluation. However, the technique cannot independently establish measured task effectiveness, interaction efficiency, or perceived usability among intended users. When such outcomes form part of the evaluation objectives, heuristic findings should be complemented by appropriate participant evidence.

While heuristic evaluation examines interaction quality against established usability principles, cognitive walkthrough focuses more specifically on whether intended users can discover, understand, and perform the actions required to achieve a particular goal. This provides a complementary inspection technique for investigating learnability and action discovery within representative task scenarios.

## Cognitive Walkthrough

Cognitive walkthrough is an inspection-based usability evaluation technique that examines whether intended users can discover, understand, and perform the actions required to achieve a particular goal. It is particularly useful for evaluating learnability and action discovery when users encounter unfamiliar interfaces, features, or interaction procedures. Unlike heuristic evaluation, which examines interaction quality against broader usability principles, cognitive walkthrough follows a representative task from its initial conditions through the actions and system responses required for successful completion.

The evaluation begins with a task scenario and a representative user profile established during [Usability Test Design and Preparation](#usability-test-design-and-preparation). The evaluator identifies one or more valid interaction paths and examines each action from the perspective of the intended user, considering their expected knowledge, previous experience, and the information available at that point in the interaction. Although the evaluator knows how the task can be completed, this knowledge should not be attributed to the intended user unless it is justified by the established user profile.

| Preparation element | Application in cognitive walkthrough                                       |
| ------------------- | -------------------------------------------------------------------------- |
| User profile        | Establish the knowledge, experience, and expectations attributed to users. |
| User goal           | Identify the outcome that the user intends to achieve.                     |
| Starting conditions | Establish the initial interface state and available information.           |
| Interaction path    | Identify a valid sequence of actions leading to the intended outcome.      |
| System responses    | Identify the interface changes and feedback associated with each action.   |
| Completion criteria | Establish how successful achievement of the user goal will be determined.  |

The identified interaction path provides a structure for the walkthrough rather than a prescribed procedure that users are expected to follow. Where several valid paths exist, evaluators may examine alternative sequences to determine whether the interface provides sufficient guidance for discovering and selecting appropriate actions. The evaluation should include relevant decision points and transitions between interface states because successful discovery of an initial action does not establish that the remaining task can be completed.

A commonly used cognitive walkthrough procedure examines four questions at each action. These questions address the relationship between the user's immediate intention, the available interaction mechanisms, their interpretation, and the feedback provided after an action is performed.

| Evaluation question                                                            | Practical consideration                                                               |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| Will the user try to achieve the correct effect?                               | Determine whether the user is likely to recognize the immediate objective.            |
| Will the user notice that the correct action is available?                     | Examine whether the relevant control or interaction mechanism is discoverable.        |
| Will the user associate the correct action with the intended effect?           | Examine whether the purpose and expected outcome of the action are understandable.    |
| After performing the action, will the user recognize progress toward the goal? | Examine whether the resulting feedback communicates the outcome and task progression. |

The first question concerns whether the user understands what needs to be accomplished at the current stage, whereas the second and third questions distinguish action discoverability from comprehension. A control may be visually prominent but use terminology or an icon that does not communicate its purpose. Similarly, a user may understand which action to perform but be unable to determine whether it succeeded when the resulting feedback is insufficient. Examining these questions separately helps identify the particular interaction property that may introduce a difficulty.

!!! example "Cognitive Walkthrough of a Product Return Process"

    An online shopping application allows customers to initiate returns for eligible products. The evaluation focuses on returning customers who are familiar with purchasing products but have not previously used the return functionality. Their goal is to initiate a return for an eligible product from a completed order, starting from the customer account page.

    The evaluator identifies a valid interaction path and examines the information and interaction mechanisms available at each stage.

    | Step | Intended action           | Available interaction mechanism             | System response                                  |
    | ---- | ------------------------- | ------------------------------------------- | ------------------------------------------------ |
    | 1    | Locate previous purchases | Select the `Orders` navigation item.        | A list of previous orders is displayed.          |
    | 2    | Locate the relevant order | Select the corresponding order.             | Order details and purchased items are displayed. |
    | 3    | Initiate a product return | Select an icon beside the eligible product. | A return request form is displayed.              |
    | 4    | Specify the return reason | Select a reason from the available options. | The selected reason is displayed.                |
    | 5    | Submit the return request | Select the `Submit return request` button.  | The request is submitted.                        |

    During the walkthrough, each action is evaluated using the four cognitive walkthrough questions. The following table presents the evaluator's assessments based on the established user profile and the available interface information.

    | Step | Correct effect | Action discoverability | Action comprehension | Progress recognition |
    | ---- | -------------- | ---------------------- | -------------------- | -------------------- |
    | 1    | Yes            | Yes                    | Yes                  | Yes                  |
    | 2    | Yes            | Yes                    | Yes                  | Yes                  |
    | 3    | Yes            | Yes                    | No                   | Yes                  |
    | 4    | Yes            | Yes                    | Yes                  | Yes                  |
    | 5    | Yes            | Yes                    | Yes                  | No                   |

    At step 3, the return mechanism is presented as an unlabeled circular arrow icon. Although the icon is visible, the evaluator identifies insufficient information for associating it with the intended product return action. At step 5, the application returns the customer to the order details page without displaying a confirmation message or an updated return status, making it difficult to determine whether the request was successfully submitted.

    These observations identify potential barriers to independent task completion. The evaluator can continue examining later actions even when an earlier action presents a potential difficulty, provided that the remaining evaluation is understood to be conditional on the user having reached the corresponding interface state.

Responses to the walkthrough questions should be supported by reasoning rather than recorded solely as positive or negative assessments. A positive assessment should identify the interface information or expected user knowledge that supports the action, while a negative assessment should explain what information is missing, misleading, or insufficient. Where the available evidence does not support a confident assessment, the evaluator should record the uncertainty and identify whether additional inspection or user-based evaluation is required.

| Assessment     | Interpretation                                                                      |
| -------------- | ----------------------------------------------------------------------------------- |
| Yes            | Available information and expected user knowledge support the intended action.      |
| No             | An identified interface property may prevent or hinder the intended interaction.    |
| Uncertain      | Available evidence is insufficient to determine the likely user interpretation.     |
| Not applicable | The question is not relevant to the evaluated action under the selected conditions. |

These assessment categories provide a practical documentation convention rather than a standardized scoring system. The number of positive or negative assessments should not be interpreted as a usability score or a measured probability of successful task completion because individual difficulties may have substantially different consequences. A single problem that prevents users from discovering an essential action may be more significant than several minor difficulties encountered during the remaining task.

Cognitive walkthrough should also consider how the information available to users changes throughout the interaction. Knowledge acquired during an earlier action may help users interpret later controls, while unexpected interface changes may invalidate assumptions established during previous stages. Evaluators should therefore assess each action within its preceding interaction context rather than treat the individual interface states as unrelated observations.

!!! example "Evaluating Knowledge Acquired During Interaction"

    An online shopping application uses a bookmark icon to allow customers to save products for later consideration. When customers first select the icon, the application displays a message confirming that the product has been added to their saved items. If the same icon is presented consistently elsewhere in the application, the knowledge acquired during the initial interaction may help customers recognize its purpose without additional instructions. However, if the icon subsequently performs a different action, the previously acquired knowledge may lead customers to form incorrect expectations about its behavior.

The evaluation may be extended to alternative paths, unsuccessful actions, and recovery activities when these are relevant to the intended user goal. For example, a walkthrough of a purchasing process may examine whether customers can determine how to continue after entering invalid delivery information or encountering an unavailable payment method. Such evaluation should focus on whether users can recognize the changed situation, discover appropriate corrective actions, understand their expected outcomes, and recognize whether recovery has succeeded.

The walkthrough can be documented using prepared task scenarios and structured evaluation records maintained within the **Test Analysis, Design and Implementation** workbook. Each record should preserve the relationship between the evaluated action, the corresponding interface state, the walkthrough question, and the reasoning supporting the assessment.

| Record element       | Information to maintain                                                          |
| -------------------- | -------------------------------------------------------------------------------- |
| Scenario reference   | Identify the evaluated task scenario and representative user profile.            |
| Action reference     | Identify the action and its position within the evaluated interaction path.      |
| Interface state      | Describe the information and interaction mechanisms available before the action. |
| Walkthrough question | Identify the question being evaluated.                                           |
| Assessment           | Record the evaluator's conclusion concerning the intended interaction.           |
| Assessment reasoning | Explain the interface evidence and user assumptions supporting the conclusion.   |
| Supporting evidence  | Reference screenshots, recordings, or relevant interface representations.        |
| Finding reference    | Associate the assessment with an identified usability finding where applicable.  |

Several negative assessments may relate to the same underlying interaction problem and should not automatically result in separate findings. For example, an unlabeled control may introduce both discoverability and comprehension difficulties, but these observations may be addressed through the same design improvement. Findings should describe the underlying problem and its potential effect on task progression, with severity determined according to the importance of the affected action, the consequences of unsuccessful interaction, and available recovery opportunities. Detailed investigation and documentation of these findings are addressed in [Usability Failure Investigation and Evaluation](#usability-failure-investigation-and-evaluation).

The reliability of cognitive walkthrough findings depends on the accuracy of the assumed user characteristics, the completeness of the evaluated interaction paths, and the evaluator's ability to distinguish their own product knowledge from that of the intended user. Although the technique can identify potential difficulties without involving representative participants, it does not establish actual task completion rates, learning performance, or user satisfaction. Where such evidence is required, the identified difficulties can guide the preparation of complementary participant studies described in [Usability Testing Level 3](../3_level/3_usability_testing.md).

Heuristic evaluation and cognitive walkthrough provide complementary inspection techniques that can be applied across different usability focus areas. Their practical application begins with navigation and information architecture, which influence how users locate information, discover functionality, and move between the stages of intended activities.

## Navigation and Information Architecture

Navigation and information architecture influence how users understand the organization of an application, locate information, discover available functionality, and move between the stages of intended activities. Although information architecture concerns the organization, categorization, and relationships of information and functionality, navigation provides the interaction mechanisms through which users access them. Their evaluation should therefore consider both the suitability of the underlying structure and the effectiveness of the mechanisms through which that structure is presented.

Usability testing of navigation should extend beyond verifying that links and navigation controls lead to their intended destinations. A navigation mechanism may operate correctly while its placement, terminology, or relationship to surrounding content makes the destination difficult to discover. Heuristic evaluation and cognitive walkthrough can help identify such difficulties by examining navigation structures and representative interaction paths from the perspective of intended users.

Information architecture should be evaluated in relation to the terminology, expectations, and activities of intended users rather than the internal technical or organizational structure of the application. Categories that are meaningful to developers or business representatives may not correspond to how users understand the available information. Evaluators should examine whether category names communicate their contents, whether related information is grouped appropriately, and whether distinctions between categories provide sufficient guidance for selecting a relevant destination. Where information reasonably belongs to several categories, providing alternative discovery paths may be more appropriate than requiring users to understand a single classification structure.

!!! example "Evaluating Product Categorization"

    An online shopping application organizes waterproof hiking shoes under the `Outdoor Equipment` category rather than the `Footwear` category. Although the categorization may reflect the retailer's internal product classification, customers looking for shoes may reasonably begin their search within `Footwear`. The evaluator identifies a potential discoverability problem because the navigation structure does not accommodate this plausible expectation. Providing access through both categories or establishing meaningful relationships between them may improve product discovery without requiring changes to the underlying product classification. In this context, the suitability of an information hierarchy depends on more than the number of categories or navigation levels. A broad structure containing many poorly differentiated options may require considerable decision effort, while a deeper structure with meaningful categories may guide users effectively toward their intended destinations. Evaluation should therefore consider the clarity of available choices, the predictability of category contents, and the effort required to reach relevant information rather than apply arbitrary limits to hierarchy depth or the number of navigation actions.

Navigation mechanisms provide different ways of accessing information and functionality within the established structure. Their suitability depends on the application, available interaction space, intended activities, and relationships between destinations.

| Navigation mechanism  | Representative evaluation considerations                                           |
| --------------------- | ---------------------------------------------------------------------------------- |
| Primary navigation    | Discoverability and clarity of access to principal application areas.              |
| Secondary navigation  | Understandable access to related functionality within a particular area.           |
| Breadcrumb navigation | Recognition of the current location and access to relevant hierarchical levels.    |
| Contextual navigation | Meaningful access to related information and actions within the current activity.  |
| Tab navigation        | Clear distinctions between available views and identification of the active view.  |
| Expandable navigation | Discoverability of additional options and recognition of expanded states.          |
| Pagination            | Understandable movement between portions of a larger information collection.       |
| Footer navigation     | Predictable access to supplementary information and relevant supporting resources. |
| Back navigation       | Predictable return to a previous location or relevant interaction state.           |
| Step navigation       | Understandable movement between stages of a structured user process.               |

The presence of a particular navigation mechanism does not independently establish good usability. Breadcrumb navigation, for example, may support orientation within a hierarchical product catalog but provide limited value within an interface that does not have meaningful hierarchical relationships. Similarly, presenting several navigation mechanisms may improve discoverability when they support different user needs, but unnecessary duplication can introduce competing choices and uncertainty about which path to follow.

User orientation becomes particularly important when an application contains multiple navigation levels, similar interfaces, or alternative paths to the same destination. Page titles, selected navigation states, breadcrumbs, contextual headings, and process indicators can provide complementary information about the user's current location and available directions. Evaluators should examine whether these indicators remain meaningful when users enter an interface directly through a saved link, notification, search result, or another application rather than assume that every interaction begins from the application's home page.

!!! example "Evaluating Orientation Within Customer Account Navigation"

    An online shopping application provides separate account sections for orders, returns, saved products, and payment methods. When a customer opens an order directly through an email notification, the application displays the order details without identifying the associated account section or providing a clear route to the order history. Although the order information is accessible, the evaluator identifies a potential orientation problem because the customer may have difficulty understanding the relationship between the displayed order and other account functionality. Evaluation should consider whether the interface provides sufficient contextual information and navigation options regardless of how the customer reached the page.

Navigation continuity concerns the preservation of information and interaction context when users move between related interfaces. Returning to a previous location should not unnecessarily require users to reconstruct earlier selections, repeat completed activities, or locate information that was already available. However, preservation of interaction state should be evaluated according to the intended activity because some transitions may legitimately reset information or establish a new context.

| Interaction scenario                  | Representative evaluation consideration                                         |
| ------------------------------------- | ------------------------------------------------------------------------------- |
| Returning from product details        | Whether relevant search results, filters, and browsing position are preserved.  |
| Moving between related account areas  | Whether users retain sufficient context to continue their intended activity.    |
| Returning to an earlier process stage | Whether previously entered information remains available where appropriate.     |
| Following a contextual link           | Whether users can return to the original activity without unnecessary effort.   |
| Opening a directly linked page        | Whether the destination provides sufficient orientation and navigation options. |
| Cancelling an activity                | Whether users return to a meaningful location with an appropriate system state. |
| Recovering from incorrect navigation  | Whether users can recognize the unintended destination and return effectively.  |

!!! example "Evaluating Navigation Continuity During Product Discovery"

    A customer applies several filtering conditions to a product catalog, scrolls through the results, and opens a product details page. After reviewing the product, the customer returns to the catalog, but the application removes the selected filters and displays the beginning of the unfiltered results. The navigation mechanism successfully returns the customer to the catalog, yet the loss of interaction context may require the customer to repeat earlier selections and locate the previous browsing position. The evaluator records this behavior as a potential usability problem and determines whether preserving the previous state would better support the intended product discovery activity.

Navigation efficiency should be evaluated in relation to the intended user goal rather than solely through the number of navigation actions. A short interaction path may require difficult decisions or knowledge that unfamiliar users do not possess, while a longer path containing clearly differentiated options may be easier to understand and follow. Evaluators should consider unnecessary transitions, repeated decisions, misleading destinations, and avoidable returns to previously visited interfaces, while recognizing that inspection identifies potential sources of inefficiency rather than establishing measured interaction effort.

Although navigation and information architecture establish how information and functionality are organized and accessed, users must also be able to recognize, interpret, and prioritize the information presented at each destination. These considerations form the basis for evaluating content, layout, and visual hierarchy.

## Content, Layout, and Visual Hierarchy

Content, layout, and visual hierarchy influence how users recognize relevant information, understand its meaning, distinguish available actions, and determine what requires their attention. Content provides the information needed to perform intended activities, while layout establishes the spatial relationships between interface elements and visual hierarchy communicates their relative importance. These aspects should be evaluated together because information that is accurate and complete may still introduce usability difficulties when its presentation makes it difficult to locate, interpret, or associate with the corresponding interaction.

Usability evaluation should consider whether the presented information supports the intended user goals and corresponds to the knowledge, expectations, and circumstances of representative users. Rather than assessing visual presentation solely according to aesthetic preferences, evaluators should examine how presentation decisions influence information comprehension, decision-making, and task progression.

Content evaluation should establish whether users receive the information necessary to understand their current situation, make informed decisions, and perform appropriate actions. The suitability of content depends on when it becomes available as well as what it communicates because information presented after a decision may be less useful than information available when that decision is made. For example, delivery restrictions and additional purchasing costs should be communicated at stages where customers can incorporate them into their purchasing decisions rather than discover them only after completing several checkout activities.

Terminology should correspond to the language and domain knowledge of intended users, with technical or specialized expressions retained where they are appropriate to the evaluated context. Consistent wording helps users associate related information and functionality across interfaces, whereas different terms for the same concept may create uncertainty about whether they represent distinct actions or conditions.

!!! example "Evaluating Content Clarity During Purchasing"

    An online shopping application displays a product price of €80, a promotional discount of €10, and delivery costs of €5. The checkout summary presents the resulting amount of €75 under the label `Adjusted amount` without explaining its relationship to the other displayed values. Although the calculation is correct, the terminology may make it difficult for customers to distinguish the final payable amount from intermediate pricing information. Presenting the amount under a recognizable label such as `Total to pay` would communicate its purpose more directly and support the purchasing decision.

The appropriate level of content detail depends on the information required for the intended activity. Excessive detail may obscure relevant information, while insufficient detail may prevent users from understanding available choices or their consequences. Evaluators should therefore examine whether content is presented at an appropriate level of detail and whether additional explanations are available when needed. Progressive disclosure, which presents essential information initially and makes supplementary information available through further interaction, can help manage complexity when the additional information is not required for an immediate decision.

| Content presentation approach | Representative evaluation consideration                                                |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| Direct presentation           | Whether essential information is immediately available when required.                  |
| Summarized presentation       | Whether summaries communicate important information without omitting relevant details. |
| Progressive disclosure        | Whether supplementary information can be discovered and accessed when needed.          |
| Contextual explanation        | Whether explanations are available near the information or action they clarify.        |
| Structured comparison         | Whether related information is presented in a form that supports comparison.           |

Progressive disclosure should not conceal information that users require before making consequential decisions. For example, presenting detailed product specifications within an expandable section may be appropriate, whereas concealing mandatory purchasing charges within an expandable section may prevent customers from recognizing the actual cost of a purchase.

Layout evaluation focuses on whether the spatial arrangement of interface elements communicates meaningful relationships and supports the intended interaction sequence. Related information should be recognizable as a group, and actions should be associated with the content or objects they affect. Alignment, spacing, positioning, and visual boundaries can support these relationships, but their suitability should be assessed according to the resulting interaction rather than compliance with arbitrary presentation rules.

| Layout characteristic | Representative evaluation consideration                                                 |
| --------------------- | --------------------------------------------------------------------------------------- |
| Proximity             | Whether related information and actions are positioned near one another.                |
| Alignment             | Whether element alignment supports recognition of relationships and reading order.      |
| Spacing               | Whether spacing distinguishes groups without unnecessarily separating related elements. |
| Visual boundaries     | Whether containers, separators, and other boundaries communicate meaningful groups.     |
| Element placement     | Whether information and actions appear where users are likely to need them.             |
| Reading sequence      | Whether the arrangement supports a meaningful progression through presented content.    |
| Spatial consistency   | Whether comparable interfaces use predictable arrangements of related elements.         |

!!! example "Evaluating Relationships Between Content and Actions"

    An online shopping application displays several saved delivery addresses, each accompanied by an address description and an editing control. The editing controls are positioned between adjacent address descriptions without sufficient spacing or visual separation, making their association with individual addresses unclear. Although each control opens the correct editing interface, the layout may cause customers to select an unintended address. Grouping each editing control with its corresponding address would communicate the relationship more clearly and reduce the likelihood of incorrect interaction.

Visual hierarchy complements spatial organization by communicating the relative importance of information and actions through characteristics such as size, weight, color, contrast, positioning, and surrounding space. Its evaluation should determine whether visual prominence corresponds to the information and decisions that are important at the current stage of interaction. An interface may contain all necessary information while directing attention toward secondary content or optional actions instead of elements required for task progression.

| Visual hierarchy mechanism | Representative evaluation consideration                                               |
| -------------------------- | ------------------------------------------------------------------------------------- |
| Typography                 | Whether text size and weight distinguish headings, primary information, and details.  |
| Color and contrast         | Whether visual emphasis communicates meaningful differences in importance or state.   |
| Positioning                | Whether prominent locations contain information relevant to the intended activity.    |
| Element size               | Whether differences in size support recognition of important information and actions. |
| Surrounding space          | Whether spacing helps distinguish significant elements from surrounding content.      |
| Visual emphasis            | Whether highlighted elements deserve the attention directed toward them.              |
| Visual consistency         | Whether comparable levels of importance receive consistent visual treatment.          |

!!! example "Evaluating Visual Hierarchy During Checkout"

    An online shopping application presents an order summary containing selected products, delivery costs, promotional offers, and the final payable amount. A promotional subscription offer occupies a prominent area and uses stronger visual emphasis than the order total and purchasing action. Although customers can locate the required purchasing information, the visual hierarchy may direct attention toward the optional subscription rather than the immediate purchasing objective. The evaluator examines whether the relative prominence of these elements supports the intended activity without unnecessarily restricting access to supplementary offers.

Visual prominence should not be confused with interaction importance in every situation. Secondary actions may require greater emphasis when they become relevant to a particular system state, such as when a payment attempt fails and the customer needs to select another payment method. Evaluation should therefore include changes in visual hierarchy across representative interaction states rather than examine only the initial appearance of an interface.

Readability and scannability influence the effort required to obtain information from presented content. Readability concerns how effectively textual information can be read, while scannability concerns how readily users can identify relevant information without examining the entire content. Typography, line length, spacing, headings, paragraph structure, and meaningful information grouping can support both properties, although their suitability depends on the type of content and intended reading activity. A detailed product description may require sustained reading, whereas a product comparison or order summary should support rapid identification of relevant characteristics and values.

| Presentation characteristic | Representative evaluation consideration                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| Text size and style         | Whether typography supports comfortable reading under representative conditions.          |
| Line length                 | Whether the width of text blocks supports continuous reading without unnecessary effort.  |
| Line and paragraph spacing  | Whether spacing helps users follow text and distinguish separate ideas.                   |
| Headings                    | Whether headings communicate content structure and support information discovery.         |
| Paragraph structure         | Whether information is organized into meaningful and manageable units.                    |
| Labels and values           | Whether corresponding labels and values can be readily associated.                        |
| Tabular presentation        | Whether structured information supports identification and comparison of relevant values. |
| Visual emphasis             | Whether emphasized content helps users identify important information.                    |

These presentation characteristics should be evaluated in relation to intended reading activities rather than universal assumptions about ideal text size, paragraph length, or information density. Requirements concerning minimum contrast, text resizing, reflow, and other accessibility properties are addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md). Usability evaluation complements these checks by examining whether the resulting presentation supports effective information discovery, reading, and comprehension even when applicable accessibility requirements are satisfied.

Information density should reflect the amount of information users need to consider during an activity and their ability to distinguish relevant elements. Interfaces supporting experienced users may appropriately present more information simultaneously when this facilitates comparison or frequent decision-making, while interfaces intended for unfamiliar users may benefit from clearer grouping and reduced initial complexity. Removing information does not necessarily improve usability because users may then need to perform additional interactions to obtain information that could have been presented together.

!!! example "Evaluating Information Density in Product Comparison"

    An online shopping application displays product comparison results containing prices, dimensions, materials, availability, delivery estimates, and detailed technical specifications. When every characteristic receives identical visual treatment, customers may have difficulty identifying the differences relevant to their purchasing decision. Grouping related characteristics, maintaining consistent alignment, and distinguishing meaningful differences can improve comparison without removing information required by customers who need more detailed specifications.

Content presentation should also be evaluated across representative devices, display conditions, and interface states. Changes in available display space may alter information order, visual prominence, grouping, and the relationship between content and corresponding actions. A desktop layout may support simultaneous comparison of several values, while a mobile layout may require users to remember information presented outside the current viewing area. The evaluation should determine whether the adapted presentation continues to support the intended activity rather than require identical visual arrangements across configurations. Technical rendering and environment-specific failures are addressed in [Compatibility Testing Level 2](../../compatibility_testing/2_level/2_compatibility_testing.md).

The presentation of information becomes particularly important when users must provide information themselves because successful data entry depends on understanding field purposes, input expectations, relationships between requested values, and the progression of interaction. These considerations are examined more specifically through usability testing of forms and data entry.

## Forms and Data Entry

Forms and data entry mechanisms enable users to provide information required to perform activities such as account registration, authentication, product purchasing, and information management. Their usability depends on whether users can understand what information is required, provide it using appropriate interaction mechanisms, and complete the activity without unnecessary effort or uncertainty. Although functional testing establishes whether entered information is processed according to specified requirements, usability evaluation examines whether the interaction supports effective and efficient data entry under representative conditions.

The evaluation of information requests should consider whether each requested value contributes to the intended activity. Unnecessary fields increase interaction effort and may introduce uncertainty about why particular information is required, especially when users are asked to provide personal or sensitive information. Evaluators should distinguish information that is essential for completing an activity from supplementary information that may be provided voluntarily or collected at a more appropriate stage.

!!! example "Evaluating Information Requests During Registration"

    An online shopping application requires customers to provide their name, email address, telephone number, date of birth, and delivery address when creating an account. Although the registration process operates correctly, several requested values are not necessary for establishing the account and are only required during subsequent purchasing activities. The evaluator examines whether postponing delivery information requests until checkout and making other nonessential fields optional would reduce registration effort without compromising applicable business requirements.

Field identification and input expectations should be evaluated together because recognizing the purpose of a field does not necessarily establish that users understand what constitutes an acceptable value. Labels should communicate the requested information, while supplementary instructions should clarify unfamiliar terminology, formatting requirements, restrictions, and other conditions that may not be apparent from the label alone. Such guidance should be available when users need it rather than introduced only after an unsuccessful submission.

| Field characteristic   | Representative evaluation consideration                                              |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Field label            | Whether the label clearly communicates the requested information.                    |
| Required field         | Whether users can recognize that providing a value is necessary.                     |
| Optional field         | Whether users can determine that a value may be omitted.                             |
| Input format           | Whether applicable formatting expectations are communicated when necessary.          |
| Input restrictions     | Whether relevant length, range, or content restrictions are understandable.          |
| Placeholder            | Whether supplementary examples assist data entry without replacing necessary labels. |
| Default value          | Whether the initial value is appropriate and does not create misleading assumptions. |
| Supporting explanation | Whether unfamiliar information requests are accompanied by relevant guidance.        |

The clarity of input expectations becomes particularly important when accepted values differ according to regional conventions, business rules, or the selected interaction context. Telephone numbers, postal codes, dates, and addresses may follow different conventions, so guidance and input restrictions should correspond to the applicable requirements rather than assume that all users provide information in the same format.

!!! example "Evaluating Postal Code Entry"

    An online shopping application accepts postal codes containing letters and numbers but does not explain the expected format. A customer enters a valid postal code containing a space, which the application rejects because its validation rules require the value without spaces. The evaluator identifies a potential usability problem concerning the relationship between input expectations and accepted formats. Depending on the applicable requirements, accepting equivalent representations or communicating the formatting restriction before entry may prevent unnecessary correction attempts.

Form organization should reflect the relationships between requested information and the sequence in which users are likely to provide it. Grouping related fields helps users understand the purpose of each form section, while a meaningful input sequence reduces unnecessary movement between unrelated values. The suitability of the organization should be assessed against representative activities rather than determined solely by the number of fields or the visual dimensions of the form.

| Organization characteristic | Representative evaluation consideration                                              |
| --------------------------- | ------------------------------------------------------------------------------------ |
| Logical grouping            | Whether related information is presented within recognizable sections.               |
| Field sequence              | Whether the order of requested information corresponds to the intended activity.     |
| Conditional fields          | Whether additional fields appear when they become relevant to previous selections.   |
| Section identification      | Whether headings communicate the purpose of individual form sections.                |
| Field dependencies          | Whether relationships between dependent values are understandable.                   |
| Form length                 | Whether the amount of information presented at once supports manageable interaction. |
| Stage division              | Whether dividing a form into stages supports comprehension and task progression.     |

Dividing a lengthy form into several stages may reduce the amount of information users need to consider simultaneously, but it can also introduce additional navigation and make relationships between previously entered values less apparent. Evaluators should therefore examine whether the selected organization supports the activity as a whole, including the ability to review earlier information and make corrections without unnecessarily repeating completed work.

The selection of input mechanisms influences both the effort required to provide information and the likelihood of unintended entries. An appropriate control should correspond to the nature of the requested value, the available options, and the circumstances under which users provide information.

| Input mechanism      | Representative evaluation consideration                                           |
| -------------------- | --------------------------------------------------------------------------------- |
| Text field           | Whether unrestricted entry is appropriate for the requested information.          |
| Text area            | Whether longer responses can be entered, reviewed, and modified conveniently.     |
| Radio buttons        | Whether mutually exclusive options can be recognized and compared.                |
| Checkboxes           | Whether independent or multiple selections are understandable.                    |
| Dropdown list        | Whether available options can be located and selected without unnecessary effort. |
| Searchable selection | Whether users can efficiently locate values within extensive option collections.  |
| Date picker          | Whether dates can be selected conveniently for the intended activity.             |
| Numeric input        | Whether numerical values can be entered and adjusted using appropriate controls.  |
| File upload          | Whether users can select, review, replace, or remove files before submission.     |

No input mechanism is inherently more usable than another in every situation. A date picker may support the selection of a nearby delivery date but introduce considerable effort when users must navigate through several decades to enter a date of birth. Similarly, a dropdown list may be suitable for a small collection of recognizable options, whereas a searchable selection mechanism may better support the identification of a value within an extensive collection.

!!! example "Evaluating Date Entry"

    An online shopping application requests a customer's date of birth through a calendar control that initially displays the current month. The control allows navigation only between consecutive months, requiring customers to perform numerous interactions to reach their birth year. Although the control supports valid date selection, its interaction mechanism is poorly suited to the requested information. Direct date entry or separate month and year selection may provide a more efficient alternative.

Input assistance mechanisms can reduce repetitive interaction and help users provide accurate information, particularly when values are already available from previous activities or can be derived from related entries. Their evaluation should consider whether the assistance remains predictable and controllable because automatically supplied information may introduce difficulties when users cannot recognize, verify, or modify it.

| Input assistance mechanism | Representative evaluation consideration                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| Autofill                   | Whether previously available information can be entered and reviewed conveniently.       |
| Autocomplete               | Whether suggested values support efficient entry without restricting valid alternatives. |
| Input suggestions          | Whether suggestions are relevant to the information being entered.                       |
| Input formatting           | Whether automatic formatting supports entry without disrupting editing.                  |
| Input masks                | Whether formatting guidance accommodates expected values and correction attempts.        |
| Saved information          | Whether previously supplied information can be reused where appropriate.                 |
| Derived values             | Whether automatically calculated or populated values are understandable.                 |
| Contextual guidance        | Whether additional instructions are available when users encounter uncertainty.          |

Automatically populated values should remain distinguishable from values that users have explicitly provided, particularly when their accuracy affects purchasing, delivery, or other consequential activities. Where modification is permitted, users should be able to replace suggested or previously stored information without unnecessary interaction. Evaluators should also consider whether assistance mechanisms accommodate alternative input methods, including pasting information and using browser-provided autofill functionality.

!!! example "Evaluating Address Entry Assistance"

    An online shopping application allows returning customers to reuse saved delivery addresses and provides address suggestions when new information is entered. During evaluation, the address suggestion mechanism replaces a manually entered apartment number with an incomplete suggested address. Although the suggestion mechanism reduces entry effort in many situations, the evaluator identifies a potential usability problem because customers may not recognize that part of their information has been removed. The evaluation should determine whether suggested addresses can be reviewed and modified without losing manually supplied details.

Validation feedback should help users recognize incorrect or incomplete information at an appropriate point during data entry. Immediate feedback can prevent unnecessary progression with invalid values, but validation performed before users have had a reasonable opportunity to complete an entry may introduce distraction and confusion. The timing and presentation of validation should therefore correspond to the nature of the input and the information available to the system.

| Validation approach           | Representative evaluation consideration                                              |
| ----------------------------- | ------------------------------------------------------------------------------------ |
| Validation during entry       | Whether feedback assists data entry without prematurely reporting incomplete values. |
| Validation after entry        | Whether users receive relevant feedback after completing an individual field.        |
| Validation during progression | Whether problems are communicated before users proceed to dependent activities.      |
| Validation on submission      | Whether remaining problems are clearly identified when submission is attempted.      |
| Cross-field validation        | Whether relationships between incompatible or dependent values are understandable.   |

Where validation identifies a problem, users should be able to determine which information requires attention, understand the applicable restriction, and correct the value without losing unrelated entries. The functional correctness of validation rules remains a separate evaluation concern, while their contribution to error prevention, feedback, and recovery is examined further in [Error Prevention, Recovery, and User Assistance](#error-prevention-recovery-and-user-assistance).

Data preservation becomes particularly important when forms contain multiple fields, depend on external services, or extend across several interaction stages. Unsuccessful submission, navigation to an earlier stage, temporary interruption, and modification of related values should not unnecessarily require users to reconstruct information that remains valid. However, preservation should respect applicable security and privacy requirements because retaining sensitive information may be inappropriate under certain conditions.

!!! example "Evaluating Data Preservation After Unsuccessful Submission"

    A customer completes a checkout form containing contact information, delivery details, and a promotional code. When the customer attempts to continue, the application rejects the promotional code and clears all previously entered delivery information. Although the invalid code is correctly rejected, the loss of unrelated valid information introduces unnecessary repetition and increases the effort required to complete the purchasing process. The evaluator examines whether the customer can correct or remove the promotional code while retaining the remaining valid entries.

Form progression and submission should communicate what has been completed, what remains necessary, and what will occur when the user performs the final action. In forms divided into several stages, progress indicators and meaningful navigation controls can help users understand the relationship between individual activities and the overall objective. Before consequential submission, users may also need opportunities to review and modify entered information, provided that these additional interactions are proportionate to the consequences of an incorrect submission.

| Interaction stage      | Representative evaluation consideration                                                   |
| ---------------------- | ----------------------------------------------------------------------------------------- |
| Starting the form      | Whether the purpose and expected information requirements are understandable.             |
| Completing a section   | Whether users can recognize when the requested information has been provided.             |
| Moving between stages  | Whether progression and return mechanisms preserve relevant information.                  |
| Reviewing information  | Whether entered values can be inspected and corrected where appropriate.                  |
| Submitting information | Whether the submission action communicates its intended outcome.                          |
| Processing submission  | Whether users receive sufficient feedback while submission is being processed.            |
| Completing submission  | Whether the resulting state communicates successful completion and relevant next actions. |

Form usability should also be evaluated under representative interaction conditions because data entry effort may vary considerably between desktop and mobile devices, input mechanisms, and usage circumstances. A form that supports efficient keyboard interaction on a desktop computer may require additional effort on a mobile device when users repeatedly switch between keyboard layouts, scroll between related fields, or lose sight of supporting instructions. Evaluation should examine whether the adapted interaction continues to support the intended activity rather than require identical presentation across devices. Detailed accessibility requirements concerning form labels, accessible names, keyboard interaction, and error identification are addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md#accessible-forms-and-error-handling).

When documenting form usability findings, evaluators should identify the affected fields or form stages, the intended user activity, the relevant starting conditions, and the observed interaction behavior. Where difficulties depend on particular values, validation responses, or previously entered information, the corresponding conditions should be recorded to support reproduction and investigation. Anticipated consequences such as increased entry effort, confusion, or abandonment should be distinguished from outcomes established through participant evidence.

Forms support activities in which users provide or modify information, while search, filtering, and sorting mechanisms help users retrieve relevant information from existing collections. Their usability depends on how effectively users can express their information needs, refine available results, and identify suitable information or objects.

## Search, Filtering, and Sorting

Search, filtering, and sorting mechanisms support information retrieval by enabling users to locate relevant items, narrow available collections, and organize results according to their needs. Search allows users to express information needs through queries, filtering restricts collections according to selected conditions, and sorting changes the presentation order of available results. Although these mechanisms serve different purposes, their usability should also be evaluated collectively because users may combine them throughout a single information discovery activity.

Functional testing establishes whether search queries, filtering conditions, and sorting rules produce the expected results, whereas usability evaluation examines whether users can understand and operate these mechanisms, interpret their outcomes, and refine their interactions without unnecessary effort. A technically correct search mechanism may still introduce usability difficulties when users cannot formulate suitable queries, recognize relevant results, or determine how to recover from unsuccessful searches.

Search functionality should be evaluated in relation to the information needs of intended users and the terminology they are likely to use. Users may know the exact name of an item, possess only partial information about it, or describe their needs using characteristics rather than established product terminology. The search interface should provide sufficient guidance for expressing these different information needs without requiring users to understand internal classification structures or query processing rules.

| Search interaction     | Representative evaluation consideration                                                 |
| ---------------------- | --------------------------------------------------------------------------------------- |
| Exact item search      | Whether users can locate known items using recognizable names or identifiers.           |
| Partial query entry    | Whether incomplete information can support meaningful search attempts.                  |
| Descriptive search     | Whether users can express information needs through relevant characteristics.           |
| Query modification     | Whether existing queries can be reviewed and refined without unnecessary reentry.       |
| Search scope selection | Whether users can understand and modify the collection within which they are searching. |
| Search history         | Whether previous queries can be recognized and reused where appropriate.                |
| Query clearing         | Whether users can remove an existing query and initiate another search conveniently.    |

The suitability of these interactions depends on the capabilities and intended purpose of the search mechanism. A search facility designed for retrieving records through unique identifiers may require more precise input than a product discovery mechanism intended for general customers. Evaluation should therefore establish whether the supported search behavior corresponds to representative information needs rather than assume that every search mechanism must accommodate unrestricted natural language queries.

!!! example "Evaluating Search Query Formulation"

    An online shopping application allows customers to search for products using their registered product names. A customer looking for a waterproof jacket enters `rain jacket`, but the application returns no results because the relevant products are registered under the term `waterproof outerwear`. Although the search mechanism operates according to its implemented matching rules, the evaluator identifies a potential usability problem because customers may not know the terminology used within the product catalog. Depending on the intended search capabilities, support for equivalent terminology, relevant suggestions, or guidance for refining unsuccessful queries may improve product discovery.

Search assistance mechanisms can help users formulate suitable queries, recognize available information, and avoid unnecessary entry effort. Their usefulness depends on whether the assistance corresponds to the current information need without unexpectedly replacing user input or restricting valid search alternatives.

| Search assistance mechanism | Representative evaluation consideration                                              |
| --------------------------- | ------------------------------------------------------------------------------------ |
| Autocomplete                | Whether suggested completions support efficient query formulation.                   |
| Search suggestions          | Whether suggested queries correspond to plausible information needs.                 |
| Spelling assistance         | Whether potential spelling mistakes can be recognized and corrected conveniently.    |
| Alternative terminology     | Whether suggested equivalent terms help users express their intended meaning.        |
| Recent searches             | Whether previously submitted queries can be recognized and reused appropriately.     |
| Suggested categories        | Whether category suggestions help users establish a suitable search scope.           |
| Automatic query correction  | Whether changes to submitted queries are communicated and can be reversed if needed. |

Automatically corrected queries require particular attention because a correction may alter the intended meaning rather than resolve an input mistake. When the application modifies a submitted query, users should be able to recognize the change and recover their original query where appropriate. Similarly, suggestions should support query formulation without creating the impression that only suggested values are permitted.

Search result presentation should enable users to determine whether the returned information corresponds to their needs and identify which results deserve further consideration. This involves more than displaying matching items because users may need to compare characteristics, distinguish similar results, understand the applied search scope, and decide whether to inspect individual items or refine the query.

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

The information presented for individual results should correspond to the decisions users are expected to make before opening additional details. Product search results, for example, may need to communicate price, availability, product type, and other distinguishing characteristics, whereas document search results may require titles, publication dates, and relevant content excerpts. Insufficient information can require users to repeatedly open individual results, while excessive detail may make comparison unnecessarily difficult. These considerations build on the presentation principles examined in [Content, Layout, and Visual Hierarchy](#content-layout-and-visual-hierarchy).

!!! example "Evaluating Search Result Differentiation"

    An online shopping application returns several laptop models with nearly identical product names and images. The results display product prices but omit processor types, memory capacities, and storage configurations, even though these characteristics distinguish the available models. Customers may therefore need to open several product details pages before identifying a suitable configuration. The evaluator examines whether presenting relevant distinguishing characteristics directly within the results would support more efficient comparison and product selection.

Filtering mechanisms enable users to restrict available collections according to characteristics relevant to their information needs. Their evaluation should consider whether available conditions are understandable, whether users can recognize the effects of their selections, and whether the filtering process supports progressive refinement without unnecessarily restricting exploration.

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

Filter terminology and organization should reflect characteristics that intended users can recognize and use when making decisions. Internally meaningful classifications may provide technically valid filtering options without supporting effective refinement. For example, filtering products by internal inventory codes may be useful for administrative users but provide little value to customers who make purchasing decisions according to price, size, material, or availability.

The selection mechanism should correspond to the nature and number of available values. A small collection of independent characteristics may be presented through checkboxes, while numerical ranges may be supported through direct value entry, predefined intervals, or adjustable range controls. Evaluation should examine whether the selected mechanism allows users to express the required conditions with appropriate precision and understand the resulting selection.

!!! example "Evaluating Price Range Filtering"

    An online shopping application provides a price range slider for filtering products between €0 and €2,000. A customer wants to restrict the results to products costing between €75 and €125, but the slider is difficult to adjust precisely because small pointer movements produce substantial changes in the selected values. Although the filtering mechanism correctly applies the resulting range, its interaction design may prevent customers from conveniently expressing a specific budget. Providing editable minimum and maximum values alongside the slider could support both approximate exploration and precise filtering.

Combining filtering conditions requires sufficient feedback about how selections affect the available collection. Users should be able to recognize whether selecting additional values broadens or restricts the results, particularly when several values can be selected within the same filter group. The evaluation should consider whether the resulting behavior corresponds to the intended filtering model and whether users can understand the relationships between selected conditions without needing knowledge of the underlying logical expressions.

| Filtering scenario              | Representative evaluation consideration                                          |
| ------------------------------- | -------------------------------------------------------------------------------- |
| Selecting multiple values       | Whether users can understand how additional selections affect available results. |
| Combining different filters     | Whether the combined effect of selected conditions remains understandable.       |
| Selecting dependent values      | Whether changes to related filtering options are communicated appropriately.     |
| Encountering unavailable values | Whether users can recognize why particular options cannot currently be selected. |
| Modifying an applied condition  | Whether refinement is possible without reconstructing unrelated selections.      |
| Removing an individual filter   | Whether users can broaden results while retaining other intended conditions.     |
| Clearing all filters            | Whether the reset action and its effect on the collection are understandable.    |

Filtering mechanisms may update results immediately after each selection or require users to confirm several selections before applying them. Immediate updates can provide useful feedback during exploration, but frequent changes may interrupt interaction or make it difficult to select several conditions. Explicit application can support more deliberate refinement, particularly on interfaces with limited display space, provided that users can distinguish selected conditions from those already applied to the results.

!!! example "Evaluating Combined Filtering Conditions"

    An online shopping application allows customers to filter footwear by size, color, price, and availability. After selecting size 42 and a maximum price of €100, a customer adds two preferred colors. The interface displays fewer results but does not indicate whether products must satisfy both color selections or either of them. The evaluator examines whether the presentation of applied conditions and resulting feedback provides sufficient information for understanding the combined selection and refining it when necessary.

Sorting mechanisms change the order in which available results are presented without inherently changing which items belong to the collection. Their usability depends on whether users can identify suitable ordering options, understand their meaning, recognize the currently applied order, and predict how selecting another option will affect result presentation.

| Sorting characteristic  | Representative evaluation consideration                                                |
| ----------------------- | -------------------------------------------------------------------------------------- |
| Sorting discoverability | Whether available ordering mechanisms can be readily identified.                       |
| Sorting terminology     | Whether ordering options communicate their intended meaning.                           |
| Sorting direction       | Whether ascending and descending order can be distinguished where applicable.          |
| Default ordering        | Whether the initial presentation order supports representative information needs.      |
| Active sorting option   | Whether the currently applied ordering condition remains identifiable.                 |
| Sorting modification    | Whether users can change the presentation order without unnecessary effort.            |
| Sorting continuity      | Whether the selected order is preserved during related interactions where appropriate. |

Sorting options should correspond to characteristics that are meaningful within the evaluated collection. Price, publication date, popularity, relevance, and alphabetical order may support different information needs, but their labels should communicate how results will be arranged. Options such as `Recommended` or `Best match` may require additional explanation when their meaning is important to user decisions or differs substantially from other available ordering mechanisms.

!!! example "Evaluating Sorting Terminology"

    An online shopping application provides sorting options labeled `Price ascending`, `Price descending`, and `Recommended`. Although each option produces the intended result order, unfamiliar customers may need to interpret the meaning of ascending and descending before selecting the appropriate option. Labels such as `Price: low to high` and `Price: high to low` may communicate the resulting order more directly without requiring knowledge of sorting terminology.

Search, filtering, and sorting should also be evaluated as interconnected mechanisms because users frequently move between them while refining their information needs. Changing a query may affect available filtering conditions, applying a filter may alter the number of results, and changing the sorting order may influence which items receive attention first. The interface should communicate these relationships and preserve relevant interaction conditions unless a change is necessary to maintain a meaningful result collection.

| Combined interaction scenario | Representative evaluation consideration                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| Filtering search results      | Whether available filters correspond to the current search collection.                                    |
| Sorting filtered results      | Whether changing the order preserves the intended filtering conditions.                                   |
| Modifying a search query      | Whether existing filters are retained or adjusted in an understandable manner.                            |
| Changing the search scope     | Whether incompatible filtering conditions are handled predictably.                                        |
| Removing a search query       | Whether the resulting collection and remaining conditions are understandable.                             |
| Returning from result details | Whether the previous query, filters, sorting order, and browsing context are preserved where appropriate. |

!!! example "Evaluating Combined Information Retrieval"

    A customer searches an online shopping application for waterproof hiking shoes, restricts the results to size 42 and a maximum price of €100, and sorts the remaining products from lowest to highest price. When the customer changes the search query to `waterproof walking shoes`, the application silently removes the size and price filters. Although the new search produces valid results, the unexpected loss of previously selected conditions may cause the customer to consider unsuitable products or repeat earlier refinement activities. The evaluator examines whether retaining compatible conditions or clearly communicating necessary changes would better support continuous product discovery.

Unsuccessful information retrieval requires particular attention because users may not understand whether the absence of results is caused by the submitted query, restrictive filtering conditions, unavailable information, or another limitation. An empty result collection should communicate the current outcome and provide meaningful opportunities for continuing the activity without implying that the requested information does not exist when the application cannot establish that conclusion.

| Unsuccessful retrieval scenario | Representative evaluation consideration                                            |
| ------------------------------- | ---------------------------------------------------------------------------------- |
| No matching search results      | Whether the outcome is understandable and suitable query refinement is supported.  |
| Excessively restrictive filters | Whether applied conditions remain identifiable and can be adjusted conveniently.   |
| Unavailable filter combinations | Whether users can recognize incompatible or unavailable selections.                |
| Irrelevant results              | Whether users can refine the query or establish a more suitable search scope.      |
| Excessive result volume         | Whether filtering and sorting mechanisms support further refinement.               |
| Interrupted result retrieval    | Whether temporary problems can be distinguished from a genuine absence of results. |

!!! example "Evaluating Recovery From an Empty Result Collection"

    An online shopping application displays no products after a customer combines several filtering conditions. The empty result page contains only the message `No products found`, while the applied filters are hidden within a collapsed panel. The customer may have difficulty determining which conditions restricted the collection and how to obtain alternative results. Displaying the applied conditions and providing convenient options for removing individual filters or clearing the selection could support recovery without requiring the customer to restart product discovery.

The responsiveness of information retrieval mechanisms can also influence interaction quality because users need to recognize when a query, filter selection, or sorting action is being processed and when the displayed results correspond to their latest interaction. Delayed or unclear updates may cause repeated actions or uncertainty about which conditions have been applied. Usability evaluation should examine the clarity and continuity of interaction during these states, while the measurement of response times and other performance requirements is addressed separately in performance testing.

When documenting usability findings, evaluators should preserve the submitted query, applied filtering conditions, selected sorting option, relevant collection state, and interaction sequence where these details are necessary to reproduce the observed difficulty. Findings should distinguish incorrect retrieval behavior from usability problems associated with expressing information needs, interpreting results, or refining selections. Where the anticipated impact concerns actual information discovery performance, complementary participant evidence may be required.

Search, filtering, and sorting rely on interaction controls and system responses that communicate available actions, selected conditions, processing states, and resulting changes. These mechanisms also support many other user activities, making their broader usability evaluation an important consideration beyond information retrieval.

## Interaction Controls and Feedback

Interaction controls enable users to perform actions, modify information, select options, and influence the state of an application, while feedback communicates how the application responds to those interactions. Their usability depends on whether users can recognize available actions, understand their expected outcomes, operate the corresponding controls, and interpret the resulting system responses. A control may function correctly without supporting effective interaction if its purpose is unclear, its operation is unpredictable, or its feedback provides insufficient information about the resulting state.

Control discoverability and comprehension are closely related because recognizing an interface element does not necessarily establish that its purpose is understood. Buttons, links, icons, and other interactive elements should provide sufficient visual or contextual information to distinguish them from noninteractive content and communicate the actions they support. These properties are commonly associated with affordances and signifiers. An affordance concerns the actions that an interaction mechanism makes possible, while a signifier communicates how or where an action can be performed. Evaluators should examine whether the available signifiers provide meaningful guidance rather than assume that users will recognize an interaction mechanism simply because it is available.

!!! example "Evaluating Control Discoverability and Comprehension"

    An online shopping application displays a small heart icon beside each product without an accompanying label or explanation. Although the icon enables customers to add products to a saved collection, unfamiliar customers may interpret it as a product rating mechanism. The evaluator examines whether the icon, surrounding context, and interaction feedback provide sufficient information to communicate its intended purpose. An understandable label or contextual explanation may improve comprehension without requiring a different underlying interaction mechanism.

The suitability of an interaction control depends on the action being performed, the nature of the available choices, and the intended interaction conditions. Controls should be evaluated according to their practical contribution to the user activity rather than according to a universal preference for particular interface components.

| Interaction control | Representative evaluation consideration                                               |
| ------------------- | ------------------------------------------------------------------------------------- |
| Button              | Whether the control communicates the action it initiates and its expected outcome.    |
| Link                | Whether the destination or navigation outcome is understandable.                      |
| Icon control        | Whether the represented action can be recognized from its appearance and context.     |
| Toggle switch       | Whether the controlled setting and its current state are understandable.              |
| Checkbox            | Whether the meaning and independence of available selections are understandable.      |
| Radio button        | Whether mutually exclusive options can be recognized and compared.                    |
| Slider              | Whether the required value can be selected with appropriate precision and effort.     |
| Expandable control  | Whether additional content can be discovered and its expanded state recognized.       |
| Contextual menu     | Whether relevant actions can be discovered within the current interaction context.    |
| Gesture control     | Whether supported gestures can be discovered, understood, and performed conveniently. |
| Drag and drop       | Whether movable elements, available destinations, and resulting changes are clear.    |

The same interaction mechanism may be appropriate in one context and introduce difficulties in another. A toggle switch may communicate an immediately applied setting effectively, whereas a checkbox may be more suitable when several preferences are selected before submission. Similarly, gesture-based interaction may provide efficient shortcuts for experienced users but create discoverability problems when the gesture is the only apparent means of performing an essential action. The evaluation should consider whether the selected mechanism supports the intended user population and whether alternative interaction methods are available where appropriate.

!!! example "Evaluating the Suitability of an Interaction Control"

    An online shopping application allows customers to remove saved products by swiping individual items horizontally. No visible removal control or contextual instruction is provided, so customers unfamiliar with the gesture may not recognize that the action is available. Although the gesture operates correctly, the evaluator identifies a potential discoverability problem and examines whether providing a visible removal action would support unfamiliar users while retaining the gesture as an efficient alternative for experienced users.

Control labels and interaction behavior should establish predictable relationships between actions and outcomes. Labels such as `Continue`, `Save`, `Apply`, and `Confirm` may be appropriate when their meaning is established by the surrounding context, but they can introduce uncertainty when several actions are available or when the consequences are not apparent. Evaluators should examine whether users have sufficient information to anticipate what will happen before activating a control, particularly when an action changes stored information, initiates an external process, or produces consequential results.

Interaction consistency supports the development and reuse of knowledge acquired during previous activities. Comparable controls should communicate similar meanings and produce predictable behavior under comparable conditions, while meaningful differences should be recognizable through their presentation or context. Consistency does not require identical controls throughout an application because different activities may justify different interaction mechanisms, provided that these differences do not introduce unnecessary uncertainty.

!!! example "Evaluating Consistency of Save Actions"

    An online shopping application provides separate interfaces for managing delivery addresses and payment preferences. In the delivery address interface, selecting `Save` stores the changes immediately, whereas selecting the same action in the payment preferences interface opens an additional confirmation stage. The difference may be justified by security or business requirements, but the evaluator examines whether the interface communicates the additional confirmation requirement and whether customers can distinguish between changes that have been saved and those awaiting confirmation.

Interaction controls may change their appearance, availability, or behavior according to the current system state. These changes should provide meaningful information about available actions and help users understand how their previous interactions have affected the interface. An unavailable control, for example, may prevent an invalid action but introduce uncertainty when users cannot determine why it is unavailable or what must be completed before it becomes available.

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

!!! example "Evaluating an Unavailable Purchasing Control"

    An online shopping application displays an unavailable `Place order` button until customers provide all required delivery information and select a payment method. The interface does not identify which information remains incomplete, requiring customers to inspect several checkout sections to determine why purchasing cannot continue. Although the control correctly prevents incomplete submission, the evaluator identifies a potential usability problem because its unavailable state provides insufficient guidance for completing the remaining activities.

Interaction efficiency should be evaluated in relation to the frequency, complexity, and importance of the supported actions. Controls used repeatedly during an activity should avoid unnecessary activation steps, repeated confirmation, or excessive movement between related interface elements. Alternative interaction mechanisms, such as keyboard shortcuts, direct value entry, and actions applied to multiple selected items, may support experienced users without replacing mechanisms intended for less familiar users.

The physical arrangement and operation of controls can also influence interaction effort. Small controls, closely positioned actions, extensive pointer movement, and repeated gestures may make interaction unnecessarily difficult under representative conditions. Evaluation should consider the intended device, input mechanism, and activity rather than establish arbitrary requirements for control dimensions or interaction counts. Applicable accessibility requirements concerning target size, keyboard operation, pointer gestures, and alternative interaction mechanisms are addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md).

System feedback complements interaction controls by communicating whether an action has been recognized, whether processing is continuing, and what outcome has occurred. Appropriate feedback reduces uncertainty about the current system state and helps users determine whether further interaction is required. Its form and timing should correspond to the nature of the action because routine interactions may require only a visible state change, whereas consequential or prolonged activities may require more explicit information.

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

Feedback may be communicated through changes to interface elements, inline messages, temporary notifications, progress indicators, dialogs, or other presentation mechanisms. The selected mechanism should reflect the importance of the information, the duration for which it remains relevant, and whether the user must respond to it.

| Feedback mechanism       | Representative evaluation consideration                                            |
| ------------------------ | ---------------------------------------------------------------------------------- |
| Control state change     | Whether the changed appearance communicates the immediate interaction outcome.     |
| Inline feedback          | Whether feedback is associated with the relevant information or interaction.       |
| Temporary notification   | Whether transient information remains available long enough to be understood.      |
| Persistent notification  | Whether important information remains available while it is relevant.              |
| Status indicator         | Whether the current state of an operation or object is recognizable.               |
| Loading indicator        | Whether ongoing processing is distinguishable from an unresponsive interface.      |
| Progress indicator       | Whether available progress information supports realistic expectations.            |
| Dialog                   | Whether interrupting the current interaction is justified by the information.      |
| Audio or haptic feedback | Whether supplementary feedback is appropriate to the intended interaction context. |

Feedback should not introduce unnecessary interruption or compete with information required for the current activity. A dialog requiring acknowledgement after every routine action may increase interaction effort without providing additional value, while a temporary notification may be insufficient for communicating an important outcome that users need to review later. Where audio or haptic feedback is used, evaluation should consider whether the information remains available through other suitable mechanisms when the feedback cannot be perceived.

!!! example "Evaluating Feedback After Adding a Product to the Shopping Cart"

    An online shopping application allows customers to add products to their shopping cart directly from product listings. After selecting `Add to cart`, the application updates the cart contents but provides no immediate confirmation near the selected product, and the cart quantity indicator is located outside the current viewing area. Customers may therefore repeat the action because they cannot determine whether the initial interaction succeeded. The evaluator examines whether contextual confirmation or another recognizable state change would communicate the outcome without interrupting product browsing.

The timing of feedback becomes particularly important when operations depend on external services or require noticeable processing time. Users should be able to distinguish an operation that has not started from one that is still processing or has already completed. Where repeated activation could produce unintended consequences, the interface should communicate the processing state and manage further interaction appropriately. However, preventing repeated activation should not leave users without meaningful options when an operation becomes unsuccessful or remains incomplete.

!!! example "Evaluating Feedback During Payment Processing"

    A customer submits a payment through an online shopping application, but the interface continues to display the payment form without indicating that processing has started. The purchasing action remains visually unchanged, creating uncertainty about whether another submission is necessary. Even if the underlying payment service prevents duplicate transactions, the absence of meaningful processing feedback may cause repeated interaction and uncertainty about the purchasing outcome. The evaluator examines whether the interface communicates the processing state and provides a recognizable completion or failure outcome. In this respect, the usability of processing feedback should be distinguished from the performance efficiency of the underlying operation. An operation may satisfy its specified response time while providing insufficient information about its current state, just as an appropriately presented progress indicator does not establish that the operation satisfies its performance requirements. Usability evaluation focuses on how users understand and manage the interaction during processing, while quantitative response time and resource utilization requirements are addressed in performance testing.

User control should be maintained throughout interactions where modification, interruption, cancellation, or reversal is appropriate. Controls and feedback should communicate which actions remain available, whether changes have been applied, and what consequences may result from interrupting an activity. The suitability of these mechanisms depends on the reversibility of the operation and its current state because some actions can be cancelled immediately, while others may have progressed beyond the point at which cancellation is possible. Evaluation of these mechanisms in relation to unintended actions and unsuccessful outcomes is developed further in [Error Prevention, Recovery, and User Assistance](#error-prevention-recovery-and-user-assistance).

Clear controls and meaningful feedback help users anticipate interaction outcomes and recognize changes in system state, but they cannot prevent every incorrect or unintended action. Usability evaluation should therefore also examine how the interface reduces the likelihood of user errors, limits their consequences, and supports effective recovery when difficulties occur.

## Error Prevention, Recovery, and User Assistance

Error prevention and recovery concern the ability of an interface to reduce the likelihood of incorrect or unintended user actions, limit their consequences, and support the continuation of intended activities when difficulties occur. Although functional testing establishes whether the application handles invalid inputs, prohibited actions, and unsuccessful operations correctly, usability evaluation examines whether users can anticipate potential problems, recognize unsuccessful outcomes, understand their causes, and perform appropriate corrective actions without unnecessary effort. However, not every unsuccessful interaction results from a user error. Difficulties may arise from unclear interface design, unexpected system behavior, unavailable resources, external service failures, or changes in interaction conditions. Evaluation should therefore consider how the interface contributes to the occurrence and resolution of problems rather than assume that unsuccessful interactions indicate insufficient user knowledge or attention.

Effective error prevention begins with understanding the circumstances under which incorrect interactions may occur. Users may misunderstand an available action, overlook relevant information, select an unintended option, provide an incorrect value, or apply previously acquired knowledge in an inappropriate context. Identifying these circumstances helps evaluators determine whether the interface provides sufficient support before an error occurs rather than relying exclusively on corrective feedback afterward.

| Potential error source       | Representative evaluation consideration                                               |
| ---------------------------- | ------------------------------------------------------------------------------------- |
| Misleading terminology       | Whether wording may lead users to misunderstand available actions or requirements.    |
| Unclear relationships        | Whether users may associate information or controls with unintended objects.          |
| Inconsistent behavior        | Whether previously acquired knowledge may lead to incorrect interaction expectations. |
| Insufficient guidance        | Whether missing information may contribute to incorrect decisions or entries.         |
| Similar interaction controls | Whether comparable controls may be confused despite producing different outcomes.     |
| Inappropriate defaults       | Whether initial selections may result in unintended outcomes.                         |
| Accidental activation        | Whether control placement or operation may contribute to unintended actions.          |
| Unclear system state         | Whether uncertainty about previous actions may lead to inappropriate repetition.      |

These conditions can be investigated through heuristic evaluation, cognitive walkthrough, and representative interaction scenarios. Particular attention should be given to actions whose consequences are difficult to reverse, activities involving unfamiliar information, and situations in which users must make decisions under time constraints or limited attention.

Error prevention mechanisms should correspond to the nature and consequences of the potential error. Clear information, appropriate interaction constraints, meaningful defaults, and timely guidance can prevent many difficulties without requiring additional interaction. More explicit mechanisms, such as warnings and confirmation requests, may be appropriate when users are about to perform actions with significant consequences.

| Prevention mechanism        | Representative evaluation consideration                                                 |
| --------------------------- | --------------------------------------------------------------------------------------- |
| Input constraints           | Whether invalid values are prevented without restricting legitimate input.              |
| Appropriate defaults        | Whether initial values support intended activities without misleading assumptions.      |
| Contextual guidance         | Whether relevant instructions are available before incorrect actions occur.             |
| Conditional availability    | Whether unavailable actions prevent invalid interaction while remaining understandable. |
| Preventive warnings         | Whether users receive relevant information about potential consequences.                |
| Confirmation requests       | Whether consequential actions can be reviewed before they are performed.                |
| Information review          | Whether users can inspect and correct important information before submission.          |
| Duplicate action prevention | Whether repeated activation is managed without introducing uncertainty.                 |
| Automatic correction        | Whether minor mistakes can be corrected without changing the intended meaning.          |

Preventive mechanisms should not introduce greater interaction difficulties than the problems they are intended to address. Requiring confirmation for every routine action may increase effort and encourage users to acknowledge messages without considering their contents, reducing the effectiveness of confirmation when it is genuinely necessary. Similarly, restrictive input mechanisms may prevent invalid values while also rejecting legitimate variations that could otherwise be accepted. Evaluation should therefore consider whether the preventive mechanism is proportionate to the likelihood and consequences of the potential error.

!!! example "Evaluating Prevention of Unintended Address Removal"

    An online shopping application allows customers to remove saved delivery addresses through an action positioned immediately beside the editing control. Selecting the removal action permanently deletes the address without providing an opportunity to review or reverse the decision. Although the removal functionality operates correctly, the proximity of the controls and the absence of a recovery mechanism may increase the consequences of accidental activation. The evaluator examines whether clearer differentiation between the actions, an appropriate confirmation request, or an opportunity to reverse the removal would provide suitable protection without introducing unnecessary interaction.

Confirmation requests should communicate the action being confirmed, the affected information or object, and any consequences that are relevant to the user's decision. Generic messages such as `Are you sure?` may provide insufficient guidance when users cannot determine precisely what will occur. Available responses should also communicate their respective outcomes so that users do not need to interpret ambiguous choices before deciding whether to continue.

!!! example "Evaluating Confirmation Before Order Cancellation"

    An online shopping application allows customers to cancel eligible orders. When a customer selects the cancellation action, the application displays a dialog containing the message `Are you sure you want to continue?` and the buttons `Yes` and `No`. The message does not identify the affected order or explain the consequences of cancellation. Although the dialog provides an additional opportunity to reconsider the action, its content may be insufficient for an informed decision. Identifying the order, explaining relevant consequences, and providing explicit actions such as `Cancel order` and `Keep order` would communicate the available choices more clearly.

Error tolerance complements preventive mechanisms by allowing users to continue their activities despite minor mistakes, variations in input, or unintended interactions. Where the intended meaning can be established reliably, an application may accommodate differences in capitalization, spacing, formatting, or other nonessential characteristics without requiring correction. However, automatic interpretation should not silently alter information when several meanings are possible or when an incorrect interpretation could produce consequential results.

For example, removing unnecessary spaces from a telephone number may support convenient data entry when the resulting value remains unambiguous, whereas automatically changing an unfamiliar delivery address may introduce incorrect information. Evaluation should examine whether tolerated variations and automatic corrections preserve user intent and whether users can recognize and modify consequential changes.

When a problem cannot be prevented or accommodated, the interface should communicate the unsuccessful outcome in a manner that supports recognition, comprehension, and recovery. Effective error communication should identify what happened, indicate the affected information or operation, and provide sufficient guidance for determining what can be done next. The amount of information required depends on the nature of the problem and the actions available to the user.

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

Error messages should provide information that is useful to the intended user rather than expose internal implementation details that do not support corrective action. Technical identifiers may assist investigation or communication with support personnel, but they should not replace understandable explanations. Where the underlying cause cannot be established reliably, the message should communicate the known condition and available options without presenting an unsupported explanation.

!!! example "Evaluating Payment Error Communication"

    A customer attempts to complete a purchase, but the payment operation is unsuccessful. The application displays the message `Transaction failed. Error 503` without explaining whether the payment was processed or whether another attempt is appropriate. Although the message indicates that a problem occurred, it does not provide sufficient information for determining the current purchasing state. The evaluator examines whether the application can communicate the known payment status, identify available recovery options, and distinguish between a confirmed unsuccessful payment and an outcome that has not yet been established. In addition, the presentation of error information should correspond to the location and scope of the problem. An invalid value associated with an individual field may be communicated through contextual feedback near that field, while an unsuccessful operation affecting an entire activity may require a more prominent notification. Where several problems occur simultaneously, a summary may help users understand the overall situation, provided that individual problems can still be located and corrected conveniently. Detailed considerations concerning validation timing and field interaction are addressed in [Forms and Data Entry](#forms-and-data-entry), while applicable accessibility requirements are examined in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md).

Error recovery involves more than communicating an unsuccessful outcome because users must also be able to perform the actions necessary to resolve the problem or establish an alternative path toward their intended goal. Depending on the interaction state and the nature of the difficulty, recovery may involve correcting information, repeating an operation, reversing an unintended action, selecting an alternative option, restoring a previous state, or obtaining additional assistance.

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

The suitability of a recovery mechanism depends on the reversibility of the action, the current system state, and the consequences of repeating or modifying the operation. Retrying an unsuccessful search may be straightforward, whereas repeating a payment attempt may require confirmation that the original transaction was not completed. Evaluators should examine whether available recovery actions correspond to the actual system state and whether users receive sufficient information to choose between them.

!!! example "Evaluating Recovery From an Unintended Cart Modification"

    A customer accidentally removes a product from the shopping cart after selecting the wrong interaction control. The application immediately updates the cart and displays a notification containing an `Undo` action. The evaluator examines whether the notification remains available long enough for the customer to recognize the unintended removal, whether the reversal mechanism is understandable, and whether the restored product retains its previous quantity and selected configuration. The evaluation also considers what recovery options remain available if the customer does not activate the reversal mechanism while the notification is displayed.

Preserving relevant information and completed work is an important aspect of recovery because resolving one problem should not unnecessarily require users to repeat unrelated activities. Previously entered values, selected options, and completed stages should remain available when they are still valid and can be retained safely. Where restoration is incomplete or particular information cannot be preserved because of security, privacy, or business requirements, the interface should communicate the resulting state and identify what must be provided again.

Recovery should also be evaluated across unsuccessful interactions that do not originate from incorrect user actions. Temporary service interruptions, unavailable resources, expired sessions, and unexpected changes in business conditions may prevent users from continuing an otherwise valid activity. Although the underlying causes and technical recovery capabilities are addressed through other testing activities, usability evaluation examines whether users can understand the changed situation and manage its consequences.

| Interaction scenario        | Representative evaluation consideration                                               |
| --------------------------- | ------------------------------------------------------------------------------------- |
| Temporary service failure   | Whether users can understand the interruption and identify suitable recovery options. |
| Expired session             | Whether users can reestablish access and resume the activity where appropriate.       |
| Unavailable resource        | Whether changes in availability and possible alternatives are understandable.         |
| Interrupted submission      | Whether users can determine the operation status before attempting another action.    |
| Changed business conditions | Whether relevant changes and their effects on the activity are communicated.          |
| Partial completion          | Whether completed and incomplete activities can be distinguished.                     |
| Unsuccessful recovery       | Whether further recovery options or appropriate assistance remain available.          |

!!! example "Evaluating Recovery From Changed Product Availability"

    A customer adds several products to a shopping cart and proceeds through checkout. Before the purchase is completed, one product becomes unavailable. The application prevents submission and identifies the affected product, but the only available recovery option requires the customer to abandon checkout and reconstruct the shopping cart. Although the application correctly prevents the purchase of an unavailable product, the recovery mechanism introduces unnecessary effort. The evaluator examines whether customers can remove or replace the unavailable product while retaining the remaining cart contents and valid checkout information.

Recovery should conclude with sufficient feedback to establish whether the corrective action has succeeded and whether the intended activity can continue. Removing an error message does not necessarily communicate that the underlying problem has been resolved, particularly when the corrective action initiates additional processing or changes related information. Users should be able to recognize the resulting state, understand any remaining limitations, and determine whether further interaction is necessary.

!!! example "Evaluating Confirmation of Successful Recovery"

    A customer enters an invalid promotional code during checkout and receives a message indicating that the code cannot be applied. After replacing it with a valid code, the original error message disappears, but the application provides no indication that the replacement has been accepted or that the purchasing total has changed. The evaluator examines whether the resulting feedback enables customers to distinguish successful correction from the temporary absence of an error message and verify the updated purchasing conditions before continuing.

Although preventive mechanisms and recovery options help users manage interaction difficulties, users may also require assistance before encountering a problem, particularly when performing unfamiliar or complex activities. The evaluation of user assistance and guidance therefore extends beyond error handling to examine how instructions, explanations, and supporting resources facilitate independent and effective interaction.

User assistance and guidance support users in understanding available functionality, learning interaction procedures, making informed decisions, and completing intended activities. Their usability depends on whether appropriate assistance can be discovered, understood, and applied when needed without introducing unnecessary interruption or interaction effort. Although an interface should communicate its purpose and operation through its design wherever possible, supplementary guidance may be necessary when users encounter unfamiliar functionality, complex procedures, specialized terminology, or consequential decisions.

Evaluation should consider the relationship between the assistance provided and the knowledge, experience, and objectives of intended users. Guidance that is valuable to unfamiliar users may introduce unnecessary interruption for experienced users, while assistance designed for experienced users may assume knowledge that others do not possess. The suitability of assistance therefore depends on its relevance, timing, presentation, and availability within the intended context of use.

User assistance can be incorporated directly into an interface or provided through separate supporting resources. Embedded assistance helps users obtain information without leaving their current activity, whereas separate resources may provide more extensive explanations of functionality, procedures, and application concepts. The selected approach should correspond to the complexity of the information and the circumstances under which users require assistance.

| Assistance mechanism       | Representative evaluation consideration                                                 |
| -------------------------- | --------------------------------------------------------------------------------------- |
| Inline instructions        | Whether essential guidance is available near the corresponding information or action.   |
| Contextual help            | Whether explanations address the functionality or interaction currently being used.     |
| Tooltips                   | Whether supplementary explanations can be discovered and understood when needed.        |
| Input examples             | Whether examples clarify expected information or supported interaction procedures.      |
| Onboarding                 | Whether introductory guidance supports initial understanding of the application.        |
| Guided walkthroughs        | Whether sequential instructions support learning or completing unfamiliar activities.   |
| Interactive tutorials      | Whether users can practice relevant interactions and understand their outcomes.         |
| Help documentation         | Whether detailed explanations can be located and applied to relevant activities.        |
| Frequently asked questions | Whether common questions and difficulties receive meaningful answers.                   |
| Support mechanisms         | Whether users can obtain additional assistance when available guidance is insufficient. |

The presence of assistance does not independently establish good usability because guidance may compensate for an interaction design that is unnecessarily difficult to understand. Evaluators should distinguish situations in which assistance provides genuinely necessary knowledge from those in which it compensates for unclear labels, misleading controls, or poorly organized functionality. Improving the underlying interaction may be more appropriate than introducing additional explanations for routine activities.

!!! example "Evaluating Assistance for an Unfamiliar Control"

    An online shopping application provides a product comparison feature represented by an unfamiliar icon. Customers must open the application's help documentation to determine what the icon represents and how to add products to the comparison. Although the documentation accurately explains the functionality, the evaluator identifies a potential discoverability and comprehension problem because a routine interaction depends on consulting a separate resource. Improving the control's presentation and providing a recognizable label may reduce the need for supplementary assistance.

Contextual guidance should provide information that corresponds to the user's current activity and the decisions required at that point. Instructions presented too early may be forgotten before they become relevant, while guidance presented only after an unsuccessful interaction may fail to prevent avoidable difficulties. Evaluators should examine whether information is available before users make decisions that depend on it and whether supplementary explanations remain accessible when circumstances change.

| Interaction condition | Representative evaluation consideration                                              |
| --------------------- | ------------------------------------------------------------------------------------ |
| Before an activity    | Whether users receive necessary information about prerequisites and expectations.    |
| During an activity    | Whether guidance corresponds to the current action and available information.        |
| At a decision point   | Whether relevant explanations support informed selection between alternatives.       |
| After a state change  | Whether guidance reflects the resulting state and newly available actions.           |
| During a difficulty   | Whether assistance addresses the problem and supports appropriate corrective action. |
| After completion      | Whether relevant information about subsequent activities is available.               |

The amount of guidance should be proportionate to the complexity and consequences of the interaction. Routine activities may require only concise labels or short explanations, whereas unfamiliar procedures and consequential decisions may justify more detailed instructions. Progressive disclosure can support this distinction by presenting essential information directly and allowing users to obtain supplementary explanations when necessary, as discussed in [Content, Layout, and Visual Hierarchy](#content-layout-and-visual-hierarchy).

!!! example "Evaluating Contextual Guidance During Product Returns"

    An online shopping application allows customers to return eligible products within an established return period. The return request form asks customers to select a return method, but information about packaging requirements, collection arrangements, and associated costs is available only within a separate help article. Customers may therefore select a return method without understanding its practical implications. The evaluator examines whether presenting relevant conditions alongside each available method would support informed decisions while retaining more detailed instructions within the help documentation.

Onboarding and guided learning mechanisms are particularly relevant when users encounter unfamiliar applications or functionality. Their purpose is to establish sufficient understanding for meaningful interaction rather than require users to memorize extensive information before beginning an activity. Evaluation should consider whether introductory guidance focuses on relevant capabilities, supports learning through interaction, and accommodates differences in user experience.

| Onboarding characteristic | Representative evaluation consideration                                             |
| ------------------------- | ----------------------------------------------------------------------------------- |
| Initial orientation       | Whether users can understand the application's purpose and principal functionality. |
| Learning sequence         | Whether introduced concepts and activities follow a meaningful progression.         |
| Practical relevance       | Whether guidance addresses activities users are likely to perform.                  |
| Interactive learning      | Whether users can apply introduced information through meaningful interaction.      |
| Guidance progression      | Whether users can recognize their position within the introductory activity.        |
| Optional participation    | Whether nonessential guidance can be skipped or dismissed where appropriate.        |
| Guidance revisitation     | Whether relevant introductory information can be accessed again when needed.        |
| Completion transition     | Whether users can proceed from guided learning to independent interaction.          |

Onboarding should not be evaluated solely according to whether users complete the introductory sequence. Successful completion may demonstrate that users can follow provided instructions without establishing that they understand the functionality or can perform corresponding activities independently. Where learnability forms part of the evaluation objectives, representative users may perform relevant tasks after completing the guidance to determine whether the acquired knowledge supports subsequent interaction.

!!! example "Evaluating Guided Introduction to Product Comparison"

    An online shopping application introduces its product comparison functionality through a guided walkthrough that highlights the comparison control and explains how selected products can be reviewed together. During the walkthrough, customers follow instructions that identify each required action. After completing the introduction, customers are asked to compare a different collection of products without further guidance. This allows evaluators to distinguish successful completion of the guided activity from the ability to apply acquired knowledge independently.

Help documentation provides more extensive assistance when users require information that cannot be presented conveniently within the primary interface. Its usability depends not only on the accuracy of individual explanations but also on whether users can locate relevant information, recognize its applicability, and transfer the provided instructions to their current activity. Documentation should therefore be evaluated through representative information needs rather than only through inspection of individual articles.

| Documentation characteristic | Representative evaluation consideration                                            |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| Information organization     | Whether help topics are grouped according to meaningful user activities and needs. |
| Topic identification         | Whether article titles communicate their purpose and expected contents.            |
| Information retrieval        | Whether relevant assistance can be located through available navigation or search. |
| Terminology consistency      | Whether documentation uses terminology consistent with the evaluated interface.    |
| Instruction accuracy         | Whether described procedures correspond to current application behavior.           |
| Instruction completeness     | Whether necessary prerequisites, actions, and expected outcomes are explained.     |
| Supporting illustrations     | Whether screenshots and illustrations clarify the corresponding instructions.      |
| Context applicability        | Whether users can determine which instructions apply to their circumstances.       |
| Alternative assistance       | Whether additional support can be obtained when documentation is insufficient.     |

Documentation accuracy should be evaluated by following representative instructions within the corresponding application version and interaction context. Changes to functionality, navigation structures, terminology, or interface presentation may make previously accurate guidance misleading. Evaluators should therefore consider documentation maintenance as part of usability regression testing when changes affect established interaction procedures.

!!! example "Evaluating Documentation After an Interface Change"

    An online shopping application redesigns its customer account area and moves saved payment methods from `Account settings` to a separate `Payments` section. The help documentation continues to describe the previous navigation structure and contains screenshots of the earlier interface. Although payment management remains available, customers following the documented procedure may be unable to locate it. The evaluator identifies a usability problem associated with outdated assistance and records the relationship between the documented instructions and the current application behavior.

Accessing assistance should not unnecessarily disrupt the activity for which help is required. Opening a help article, displaying a contextual explanation, or contacting support may introduce a temporary transition away from the primary interaction, but users should be able to return to the original activity without losing relevant information or repeating completed work. This consideration is particularly important during lengthy forms, purchasing procedures, and other activities involving information that users have already provided.

!!! example "Evaluating Interaction Continuity When Accessing Assistance"

    A customer completing a checkout form encounters an unfamiliar delivery restriction and opens the corresponding help article. Returning from the article reloads the checkout page and removes previously entered delivery information. Although the article provides an accurate explanation, obtaining assistance introduces unnecessary repetition and interrupts the purchasing activity. The evaluator examines whether contextual presentation or preservation of the checkout state would allow customers to obtain the required information and continue their activity.

Assistance should remain manageable under representative interaction conditions because its presentation and availability may differ across devices and input mechanisms. Guidance that depends exclusively on pointer hovering, for example, may not be conveniently available during touch interaction. Similarly, an extensive help panel may obscure information that users need while following its instructions on a smaller display. Evaluation should determine whether assistance remains discoverable and applicable without unnecessarily restricting access to the primary interface. Applicable accessibility requirements concerning supplementary content and interaction mechanisms are addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md).

The use of assistance should not automatically be interpreted as evidence of poor usability. Consulting documentation may be appropriate for complex or infrequently performed activities, whereas repeated requests for assistance during routine interactions may indicate that the interface does not provide sufficient guidance. Evaluation should distinguish between independently completed activities, activities completed using available product assistance, and activities requiring external intervention from an evaluator or another person. This distinction becomes particularly important when usability requirements specify independent task completion.

The usability focus areas examined throughout the preceding sections provide a basis for evaluating individual interface properties and interaction mechanisms. However, satisfactory results within these areas do not independently establish that users can achieve their intended goals because difficulties may arise from the relationships between otherwise usable components, interfaces, and interaction stages. Evaluating these relationships requires usability testing of complete user processes.

## Usability Testing of Complete User Processes

Usability testing of complete user processes examines whether intended users can achieve meaningful goals through a sequence of related interactions, decisions, and system responses. Although individual interfaces and interaction mechanisms may provide satisfactory usability when evaluated independently, difficulties may emerge from their relationships, transitions, dependencies, and cumulative interaction effort. Evaluation at the process level therefore integrates the usability focus areas examined throughout the preceding sections and considers their combined contribution to successful goal achievement.

Functional testing of a complete process establishes whether the participating functionality produces the expected business outcome, whereas usability evaluation examines whether users can achieve that outcome effectively, efficiently, and with an appropriate level of satisfaction under representative conditions. A purchasing process may correctly create an order and process its payment while requiring customers to repeatedly provide information, interpret inconsistent terminology, or navigate between unrelated interfaces. Such difficulties may not become apparent when individual features are evaluated separately.

The selection of processes should be guided by the intended user goals, established usability requirements, representative contexts of use, and identified usability risks. Processes involving essential functionality, frequent activities, unfamiliar procedures, consequential decisions, or multiple interacting capabilities may require particular attention. Their evaluation boundaries should correspond to meaningful user outcomes rather than individual application pages, technical components, or isolated business operations.

| User process           | Intended user outcome                                               |
| ---------------------- | ------------------------------------------------------------------- |
| Account registration   | Establish an account that can be used to access relevant services.  |
| Account recovery       | Restore access to an existing account.                              |
| Product discovery      | Identify a product that satisfies specified purchasing needs.       |
| Product purchasing     | Complete a purchase and recognize the resulting order status.       |
| Order management       | Locate and manage an existing order according to available options. |
| Product return         | Initiate a return and understand the remaining return activities.   |
| Preference management  | Modify personal preferences and verify that changes are applied.    |
| Information submission | Provide required information and recognize successful submission.   |

The starting and completion conditions of a process should be defined from the user's perspective because the technical completion of an operation does not necessarily establish achievement of the intended goal. For example, successful payment processing may represent an intermediate system outcome within a purchasing process, while the customer also needs to recognize that an order has been created and understand any remaining activities. These boundaries provide a basis for preparing representative task scenarios using the principles established in [Usability Test Design and Preparation](#usability-test-design-and-preparation).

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

    These stages describe the activities involved in achieving the intended outcome without prescribing the exact interaction path that customers must follow. Customers may discover suitable products through category navigation, search, filtering, or another supported mechanism, provided that the resulting purchase satisfies the established task conditions.

A complete process should be evaluated as a continuous interaction rather than a collection of independently executed checks. Resetting the application state between stages or preparing each interface separately may conceal difficulties associated with information preservation, accumulated decisions, and knowledge acquired during earlier interactions. Evaluators should therefore follow representative processes from their established starting conditions while preserving the interaction history and system state resulting from preceding activities.

The techniques established in [Heuristic Evaluation](#heuristic-evaluation) and [Cognitive Walkthrough](#cognitive-walkthrough) can be applied throughout the process to investigate recurring problems, action discovery, and the interpretation of feedback across successive stages. Checklist-based evaluation supports examination of established process requirements.

Process progression should communicate the relationship between the current activity and the overall user goal. Where a process contains several stages, users may need to understand which activities have been completed, what remains necessary, and whether earlier decisions can still be modified. However, explicit progress indicators are not required for every process because a short or familiar activity may communicate its progression sufficiently through the interface itself. Evaluation should determine whether the available information supports orientation and informed progression rather than require a particular presentation mechanism.

Building on [Navigation and Information Architecture](#navigation-and-information-architecture), [Content, Layout, and Visual Hierarchy](#content-layout-and-visual-hierarchy), and [Forms and Data Entry](#forms-and-data-entry), transitions between process stages require particular attention because they may introduce difficulties even when the participating interfaces are individually understandable. Information presented in one stage may be required in another, earlier selections may influence available options, and changes in terminology or presentation may affect the interpretation of previously acquired knowledge.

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

!!! example "Evaluating Continuity Between Purchasing Stages"

    A customer selects a product, chooses home delivery, and enters the required delivery information. During payment preparation, the customer decides to change the delivery method to collection from a designated location. The application allows the customer to return to the delivery stage, but changing the delivery method also clears the previously supplied contact information and removes the selected payment method.

    Although each checkout stage operates correctly when evaluated independently, the transition introduces unnecessary repetition because unrelated information is lost when the delivery selection changes. The evaluator examines whether information that remains valid can be preserved and whether changes affecting dependent information are communicated clearly.

The cumulative interaction effort of a complete process may differ substantially from the effort associated with its individual stages. Small inconveniences such as repeated confirmations, redundant information requests, unnecessary navigation, and recurring explanations may have limited significance in isolation but become considerable when experienced throughout a longer activity. Evaluation should therefore consider how interaction demands accumulate and whether the combined effort remains proportionate to the intended outcome.

| Source of cumulative effort | Representative evaluation consideration                                              |
| --------------------------- | ------------------------------------------------------------------------------------ |
| Repeated information entry  | Whether users must repeatedly provide information that is already available.         |
| Repeated decisions          | Whether previously established preferences must be selected unnecessarily.           |
| Unnecessary transitions     | Whether movement between interfaces contributes meaningfully to the activity.        |
| Repeated confirmation       | Whether confirmation requests are justified by the associated consequences.          |
| Information recall          | Whether users must remember information that could remain available.                 |
| Interaction repetition      | Whether routine actions must be performed more frequently than necessary.            |
| Repeated assistance         | Whether users must repeatedly obtain guidance for comparable activities.             |
| Recovery effort             | Whether resolving difficulties requires disproportionate repetition of earlier work. |

Evaluators should not interpret every additional action or decision as an inefficiency because some interactions provide necessary opportunities for review, informed consent, security verification, or error prevention. The significance of cumulative effort should be assessed in relation to the user goal, applicable requirements, and consequences of incorrect interaction. Establishing actual interaction efficiency requires participant evidence and appropriate usability measurements, which are addressed in [Usability Testing Level 3](../3_level/3_usability_testing.md).

!!! example "Evaluating Cumulative Effort During Checkout"

    An online shopping application requires customers to confirm their contact information, delivery address, delivery method, billing address, and payment selection through separate dialogs. Each dialog communicates its purpose clearly and operates consistently, but customers must repeatedly acknowledge information that they have already reviewed. The evaluator identifies a potential process-level usability problem because the combined confirmation effort may be disproportionate to the purchasing activity. Consolidating relevant information into a meaningful review stage could reduce repetition while preserving necessary opportunities for verification.

Complete user processes should also support relevant differences in user goals, experience, preferences, and interaction circumstances. A first-time customer may require guidance when selecting delivery and payment options, whereas a returning customer may benefit from reusing previously supplied information. Similarly, users may need to modify earlier decisions, interrupt an activity, or follow an alternative path when the original conditions change. Evaluating only the shortest or most straightforward interaction path may therefore overlook difficulties encountered during legitimate variations of the same process.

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

The selection of process variations should reflect representative usage conditions and identified risks rather than attempt to evaluate every possible interaction sequence. A variation is particularly relevant when it introduces different decisions, information requirements, transitions, or recovery mechanisms that may affect usability. Several technically distinct paths may provide equivalent interaction experiences, while a relatively small change in process conditions may introduce a substantially different usability challenge.

!!! example "Evaluating Alternative Purchasing Paths"

    An online shopping application supports purchasing through both guest checkout and registered customer accounts. Guest customers must provide contact and delivery information, while registered customers can reuse saved addresses and payment preferences. Although both paths produce the same business outcome, their interaction requirements differ. The evaluation examines whether guest customers can understand the required activities without being unnecessarily directed toward registration and whether registered customers can review or modify previously stored information without losing the benefits of reuse.

Process recovery should be evaluated in relation to the complete activity because resolving an individual error does not necessarily establish that users can continue toward their original goal. A corrective action may restore the immediate interface while removing earlier selections, invalidating completed stages, or introducing uncertainty about the overall process state. The principles established in [Error Prevention, Recovery, and User Assistance](#error-prevention-recovery-and-user-assistance) should therefore be applied to the consequences of difficulties across the remaining process rather than only to the affected interaction.

!!! example "Evaluating Purchasing Recovery After a Payment Failure"

    A customer completes product selection, cart review, and delivery preparation before submitting a payment. The payment provider confirms that the transaction was unsuccessful, and the application offers the customer an opportunity to select another payment method. However, selecting this option returns the customer to the beginning of checkout and requires previously completed information to be entered again.

    The evaluator identifies a potential process-level usability problem because recovery from the payment failure introduces unnecessary repetition of unrelated activities. The evaluation examines whether valid purchasing information can be preserved, whether the customer can recognize the current payment and order states, and whether an alternative payment method can be selected without restarting the purchasing process.

Some user processes extend beyond a single application and involve external services, communication channels, or interactions occurring at different times. Purchasing may involve an external payment provider, account recovery may require access to an email application, and product returns may require instructions delivered after a request has been submitted. Where these transitions fall within the established evaluation scope, evaluators should examine whether users can understand why the transition occurs, recognize the relationship between participating services, and determine how to continue the intended activity. In practice, the evaluation of externally provided interfaces may be limited by available access, test environments, or organizational responsibilities. Such limitations should be recorded because excluding a participating interaction may prevent a complete assessment of the user process. Nevertheless, the application can still be evaluated with respect to the guidance provided before the transition, the preservation of relevant context, and the communication of resulting states after users return.

Process completion extends the principles established in [Interaction Controls and Feedback](#interaction-controls-and-feedback) from individual actions to overall goal achievement. The interface should provide sufficient information for users to recognize that their intended outcome has been achieved and determine whether further activities remain necessary. The interface should distinguish successful completion from intermediate states such as submitted, awaiting confirmation, or processing. This distinction becomes particularly important when a process initiates an operation that will be completed later or depends on an external service.

!!! example "Evaluating Recognition of Purchasing Completion"

    A customer submits a purchase and receives the message `Request received`. The application does not indicate whether an order has been created, whether payment has been confirmed, or whether additional action is required. Although the underlying system has successfully completed the purchase, the presented outcome does not provide sufficient information for the customer to recognize achievement of the intended goal.

    The evaluator examines whether the confirmation communicates the established order status, provides a recognizable order reference, and identifies relevant subsequent activities. If payment or order confirmation remains pending, the interface should communicate that condition rather than present the process as successfully completed.

Process-level evaluation coverage should reflect the relationships between selected user processes, representative user profiles, interaction conditions, applicable requirements, and relevant process variations. Evaluating every individual interface does not establish that all meaningful process transitions have been examined, just as successful execution of one interaction path does not establish that alternative paths provide equivalent usability. The **Test Coverage Matrix** can be used to maintain visibility of these relationships and identify areas requiring additional evaluation.

When documenting process findings, evaluators should preserve the interaction history needed to establish how a difficulty originated, which stages were affected, and how the observed behavior influenced subsequent activities. This evidence, together with findings from individual interaction mechanisms, provides the basis for investigating usability failures and evaluating applicable requirements.

## Usability Failure Investigation and Evaluation

Usability failure investigation establishes the relationship between an observed interface condition, the intended user activity, and the applicable evaluation criterion. Testers should reproduce the interaction under relevant starting conditions and determine whether the problem concerns a violated requirement, a deviation from an established interaction principle, or a potential difficulty requiring further evidence. A successful functional outcome does not exclude a usability problem, while an anticipated user difficulty should not be reported as observed participant behavior.

| Investigation element | Information to establish                                                            |
| --------------------- | ----------------------------------------------------------------------------------- |
| Context               | Product version, intended user profile, task, and relevant interaction conditions.  |
| Observation           | Actual interface behavior and the sequence necessary to reproduce it.               |
| Evaluation basis      | Applicable requirement, design specification, or usability principle.               |
| Consequence           | Observed effect on the interaction and any anticipated effect on the user goal.     |
| Evidence              | Screenshots, recordings, interaction history, and relevant test data.               |
| Significance          | Importance of the affected task, extent of the problem, and available alternatives. |

!!! example "Investigating a Checkout Interaction Problem"

    A customer can change the delivery method during checkout, but doing so clears unrelated contact information. The tester reproduces the behavior, identifies the affected stages, and records the additional data entry required to continue. If an approved requirement specifies preservation of unrelated information, the observation establishes a requirement failure. Otherwise, the finding can be justified against applicable interaction principles, with its anticipated effect on customers distinguished from measured user performance.

Findings should be recorded in the **Defect Register** or the appropriate evaluation work product. Related observations may be consolidated when they arise from the same underlying problem, while preserving the affected scenarios and evidence. Severity should reflect the importance of the user goal, the consequences of the difficulty, and the availability of reasonable alternatives rather than the number of violated heuristics. Confirmation testing should reproduce the original conditions after correction, with regression testing addressing related interfaces and process transitions.

Evaluation results should be traced to applicable requirements and planned coverage using the **Requirements Traceability Matrix** and **Test Coverage Matrix** where appropriate. Distinguish satisfied, not satisfied, inconclusive, and not evaluated requirements, excluding genuinely inapplicable requirements from applicable coverage calculations. Counts of executed checks and recorded findings describe testing progress rather than overall usability. The distinction between testing progress and quality measurements follows the principles established in [Quality Measurement and Metrics](../../../quality_models_and_characteristics/2_level/2_quality_models_and_characteristics.md#quality-measurement-and-metrics). Inspection alone cannot establish population-level task completion rates, satisfaction, or measured efficiency.

The **Test Progress Report** and **Test Completion Report** should communicate established findings, unresolved risks, coverage limitations, and the need for further evaluation. Acceptance of an unresolved risk does not change the underlying evaluation outcome. [Usability Testing Level 3](../3_level/3_usability_testing.md) extends these activities through complementary user-based studies, analytical techniques, comparative evaluation, and usability measurement.
