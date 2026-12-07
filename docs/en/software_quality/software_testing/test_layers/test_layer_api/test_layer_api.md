# Test Layer API

## Table of Contents: Test Layer API

- [API Testing Objectives and Scope](#api-testing-objectives-and-scope)
- [API Testing Environment and Preparation](#api-testing-environment-and-preparation)
- [Functional Testing Through the API](#functional-testing-through-the-api)
- [API Contract and Validation Testing](#api-contract-and-validation-testing)
- [Authentication and Authorization Testing](#authentication-and-authorization-testing)
- [Testing API Workflows and State Changes](#testing-api-workflows-and-state-changes)
- [API Testing Tools](#api-testing-tools)
- [Investigating and Recording API Test Results](#investigating-and-recording-api-test-results)

Testing through an **application programming interface (API)** enables the evaluation of application behavior through programmatic interactions with exposed functionality. These evaluations involve invoking operations, providing input, and examining the returned information, resulting application behavior, and changes in state against established expectations. Depending on the application architecture and the exposed interface, API testing may examine individual operations, communication between software components, or sequences of related operations involving integrated functionality. Understanding the objectives and scope of API testing therefore provides the foundation for determining which aspects of application behavior and interface communication require evaluation through this interaction point.

## API Testing Objectives and Scope

The primary objective of **API testing** is to determine whether the operations exposed through an application programming interface support the intended programmatic interactions, produce the required outcomes, and exchange information according to applicable functional and non-functional requirements. Depending on the evaluation objectives, the **test object** may be the exposed interface itself, an application capability accessible through it, or a sequence of related operations involving integrated application functionality.

Testing through an API involves **interaction points**, through which testers invoke operations and provide input, and **observation points**, through which they obtain information about the resulting behavior. In request-response APIs, these interactions typically involve sending requests to exposed operations and examining the corresponding responses. For example, a tester may invoke an operation that modifies the quantity of a product in a shopping cart and examine whether the returned information reflects the accepted quantity and corresponding subtotal.

Although APIs may follow different architectural styles and communication mechanisms, the examples in this chapter primarily concern HTTP-based APIs that exchange structured information. Within this context, the following table illustrates common interaction and observation points.

| Interaction point      | Interaction performed                         | Observable behavior                                  |
| ---------------------- | --------------------------------------------- | ---------------------------------------------------- |
| Resource endpoint      | Access or manipulate an exposed resource      | Returned resource information or operation outcome   |
| Request method         | Specify the intended operation                | Behavior associated with the requested operation     |
| Path parameter         | Identify a particular resource                | Information or behavior associated with the resource |
| Query parameter        | Specify filtering, sorting, or other options  | Returned information reflecting the supplied options |
| Request header         | Provide metadata or authentication information | Response behavior associated with the supplied values |
| Request body           | Provide structured input for an operation     | Processing result, validation response, or feedback  |

The information available for observation may include response status codes, headers, returned data, error information, and response timings. Depending on the operation, evaluating its outcome may also require subsequent requests to examine whether the expected changes in application state have occurred. For example, after requesting a shopping cart quantity modification, the tester may retrieve the cart information to determine whether the accepted quantity has been retained.

As illustrated in the following diagram, testers interact with exposed application operations through API requests and evaluate the resulting responses and observable application states against established expectations.

![API testing interaction and observation points](./assets/images/api_testing_interaction_and_observation_points.png)

Applying the principles established in [Test Scope and Objectives](../../test_managment/test_planning/test_planning.md#test-scope-and-objectives), the **scope of API testing** is determined by the exposed operations, application capabilities, applicable interface specifications, intended integration scenarios, and product risks. The scope may concern individual operations or extend across related operations where their combined behavior is relevant to the evaluation objectives. The following table illustrates common evaluation areas within API testing.

| Evaluation area           | Focus of API testing                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------ |
| Functional behavior       | Whether exposed operations produce the required application outcomes.                 |
| Information exchange      | Whether requests and responses contain the required information.                     |
| Interface contract        | Whether exchanged information and operation behavior conform to the defined contract. |
| Input validation          | Whether valid and invalid input is handled according to applicable requirements.     |
| Authentication            | Whether access is granted or denied according to identity verification requirements.  |
| Authorization             | Whether operations and resources are accessible according to assigned permissions.    |
| Application state         | Whether operations produce the required changes in observable application state.      |
| Operation workflows       | Whether related operations maintain the required progression and consistency.         |
| Error handling            | Whether unsuccessful operations produce the required error responses and behavior.    |
| Non-functional behavior   | Whether applicable quality requirements can be evaluated through the API.             |

The expectations for these evaluations may be established through functional and non-functional requirements, acceptance criteria, API documentation, interface contracts, data schemas, business rules, and integration specifications. Their relevance depends on the selected evaluation objectives. For example, a business rule may establish the permitted product quantity in a shopping cart, while the API contract may establish how the quantity is supplied, how the accepted value is represented in the response, and how invalid input is reported.

API testing identifies the perspective through which an evaluation is performed rather than a separate test level or test type. As established in [Levels of Testing](../../levels_of_testing/overview.md) and [Types of Testing](../../types_of_testing/overview.md), component integration testing may examine communication between software components through their interfaces, system testing may evaluate integrated application functionality through exposed API operations, and system integration testing may examine interactions between systems. Both functional and non-functional evaluations may involve APIs when they provide suitable access to the behavior or characteristics being examined.

!!! example "Establishing the objectives and scope of API testing for an online shop"

    Consider an online shop that exposes shopping cart and checkout functionality through an HTTP-based API. The selected scope includes retrieving shopping cart information, adding and removing products, modifying product quantities, validating supplied information, and accessing checkout review information.

    The following table relates the selected evaluation objectives to the corresponding API interactions and expected observable behavior.

    | Evaluation objective         | API interaction                              | Expected observable behavior                                      |
    | ---------------------------- | -------------------------------------------- | ----------------------------------------------------------------- |
    | Verify cart retrieval        | Request shopping cart information            | The response contains the required cart information.               |
    | Verify product addition      | Request the addition of an available product | The operation succeeds and the product is present in the cart.    |
    | Verify quantity modification | Request a change to the product quantity     | The accepted quantity and corresponding subtotal are updated.      |
    | Verify quantity validation   | Submit a quantity outside the permitted range | The invalid quantity is rejected as specified.                    |
    | Verify response structure    | Retrieve shopping cart information           | The returned information conforms to the defined API contract.    |
    | Verify access restrictions   | Attempt to access another customer's cart    | Access is denied according to the authorization requirements.     |
    | Verify product removal       | Request the removal of a product             | The operation succeeds and the product is no longer in the cart.  |
    | Verify checkout consistency  | Request checkout review information          | The selected product, accepted quantity, and subtotal are retained. |

    These objectives establish what needs to be evaluated through the API without yet defining the complete requests, test data, expected response structures, or execution sequences required for individual test cases. The selected scope concerns shopping cart operations and their relationship to checkout review rather than the complete purchasing process.

API checks may be performed manually using suitable API testing tools or through automated execution, as examined in [Test Execution](../../test_execution/overview.md). Regardless of the execution approach, the selected operations must be accessible under conditions that support meaningful evaluation. Since API behavior may depend on the application version, endpoint configuration, authentication credentials, assigned permissions, available test data, and existing resource states, preparing the testing environment involves establishing these conditions together with the interface specifications needed to construct requests and evaluate their responses.

## API Testing Environment and Preparation

Preparing for API testing involves establishing the environmental conditions, interface specifications, test data, and application states required to invoke the selected operations and evaluate their outcomes. Applying the principles established in [Test Environment and Resource Planning](../../test_managment/test_planning/test_planning.md#test-environment-and-resource-planning), preparation ensures that requests can be constructed and executed against the intended application version under conditions that support meaningful and reproducible evaluations.

The conditions required for API testing depend on the exposed operations, application architecture, access requirements, and objectives of the evaluation. The following table illustrates common preparation considerations.

| Preparation area        | Purpose of preparation                                                               |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Test basis              | Establish the expected operation behavior, interface contract, and applicable rules.  |
| Application version     | Identify the build or version intended for evaluation.                               |
| Test environment        | Establish the designated environment and its relevant configuration.                 |
| API base URL            | Identify the base address through which the selected API is accessible.               |
| API version             | Identify the interface version applicable to the selected operations.                 |
| API documentation       | Identify available operations, request requirements, and expected responses.          |
| Authentication          | Establish the credentials or authentication information required for access.           |
| Authorization           | Establish accounts, roles, and permissions relevant to the selected evaluations.      |
| Application state       | Establish the resource states and conditions required before execution.               |
| Test data               | Prepare the input values, resource identifiers, and associated information.           |
| External dependencies   | Establish the availability or controlled behavior of supporting systems and services. |
| Execution configuration | Configure the tools and settings required to construct and execute API requests.      |

The **test basis** provides the expectations against which API behavior is evaluated, while API documentation describes how the exposed operations can be accessed and invoked. Depending on the application, this documentation may be provided through interface specifications, integration guides, or machine-readable descriptions such as an OpenAPI specification. These sources may describe available endpoints, supported HTTP methods, parameters, request and response structures, authentication requirements, and expected error responses. However, the documentation must correspond to the evaluated API version, and any inconsistencies between the documented interface and other applicable requirements may require clarification before execution.

Accessing the intended API requires identifying its **base URL** and the paths associated with the selected operations. The base URL identifies the common address used to access the API within a particular environment, while operation paths identify the exposed resources or capabilities. Applications may provide separate API addresses for development, testing, staging, and production environments, with differences in deployed versions, configuration, available data, and connected services. Establishing the intended address and environment helps prevent evaluations from being performed against an unintended deployment or affecting resources outside the authorized testing scope.

!!! example "Identifying API operations for shopping cart testing"

    Consider an online shop that exposes shopping cart functionality through an HTTP-based API. The tester identifies the following illustrative base URL for the designated test environment.

    `https://api.test.example.com/v1`

    The API documentation describes the following operations relevant to the selected testing scope.

    | HTTP method | Operation path                 | Intended operation                         |
    | ----------- | ------------------------------ | ------------------------------------------ |
    | GET         | `/cart`                        | Retrieve the customer's shopping cart.     |
    | POST        | `/cart/items`                  | Add a product to the shopping cart.        |
    | PATCH       | `/cart/items/{itemId}`         | Modify an existing shopping cart item.     |
    | DELETE      | `/cart/items/{itemId}`         | Remove an existing shopping cart item.     |
    | GET         | `/checkout/review`             | Retrieve checkout review information.      |

    Combining the base URL with an operation path establishes the address used to access the corresponding operation. For example, shopping cart information may be retrieved by sending a GET request to the following URL.

    `https://api.test.example.com/v1/cart`

    The `{itemId}` placeholder represents an identifier that must be replaced with the identifier of an existing shopping cart item when constructing the applicable request.

    These operations represent an illustrative API design for the online shop. The actual operation paths, supported methods, and request requirements must be obtained from the interface specification of the application under test.

Once the relevant operations and their addresses have been identified, the tester establishes the **access conditions** required to invoke them. APIs may require authentication information, such as access tokens, API keys, or other credentials, while authorization rules determine which operations and resources an authenticated identity is permitted to access. Preparing suitable test accounts and credentials enables the tester to establish both permitted and restricted access conditions according to the selected evaluation objectives. Detailed evaluation of these mechanisms is examined in [Authentication and Authorization Testing](#authentication-and-authorization-testing).

Credentials and other environment-specific values may be maintained separately from individual request definitions through configuration settings or environment variables. This separation supports the reuse of requests across authorized environments without repeatedly modifying their contents. Sensitive values, including passwords, API keys, and access tokens, should be stored and handled through appropriate mechanisms rather than embedded directly in shared test definitions or result records.

In addition to establishing access to the selected operations, the tester must prepare the **application state and test data** required for their evaluation. API operations frequently depend on existing resources, resource relationships, and conditions established by preceding operations. For example, modifying a shopping cart item requires an existing item with an identifiable resource identifier, while evaluating quantity restrictions may require a product with known stock availability and an established permitted quantity range.

Test data preparation therefore involves more than selecting values to include in a request. It also requires establishing the resources and conditions that determine how those values should be processed. The following table illustrates preparation considerations associated with different shopping cart operations.

| Selected operation       | Required application state                    | Relevant test data                              |
| ------------------------ | --------------------------------------------- | ----------------------------------------------- |
| Retrieve cart information | An accessible shopping cart exists.           | Customer identity and expected cart contents.   |
| Add a product            | The product is available for addition.         | Product identifier and requested quantity.      |
| Modify product quantity  | The selected product exists in the cart.       | Cart item identifier and requested quantity.    |
| Evaluate quantity limits | Applicable quantity restrictions are known.    | Valid and invalid quantity values.              |
| Remove a product         | The selected cart item exists.                 | Identifier of the item to be removed.           |
| Retrieve checkout review | The cart satisfies the conditions for checkout. | Expected products, quantities, and subtotals.   |

The required starting state may be established through supported API operations, approved test data preparation mechanisms, or predefined test resources. The selected approach should provide sufficient control over the conditions relevant to the evaluation. Where operations modify application state, the tester should also consider how the required conditions will be restored before subsequent executions. For example, repeatedly adding a product to the same shopping cart without restoring its initial contents may influence the observed quantity and subtotal, making successive results unsuitable for direct comparison.

!!! example "Preparing an API check for shopping cart quantity modification"

    Consider the shopping cart functionality of an online shop in **Build A**. The applicable requirements establish that the permitted quantity for the selected product is a whole number between 1 and 5, and that an invalid quantity must not replace the previously accepted quantity.

    The tester prepares the following conditions before evaluating the quantity modification operation.

    | Preparation area     | Established condition                                              |
    | -------------------- | ------------------------------------------------------------------ |
    | Application version  | Build A.                                                           |
    | Test environment     | Designated API testing environment.                                |
    | API base URL         | `https://api.test.example.com/v1`                                   |
    | API operation        | `PATCH /cart/items/{itemId}`                                        |
    | Authentication       | Valid authentication information for the approved test account.    |
    | Authorization        | The account is permitted to modify its own shopping cart.          |
    | Product identifier   | `PROD-001`                                                         |
    | Cart item identifier | `ITEM-001`                                                         |
    | Product unit price   | €20                                                                |
    | Stock availability   | Sufficient stock to support all permitted quantities.               |
    | Initial quantity     | 1                                                                  |
    | Initial subtotal     | €20                                                                |
    | Applicable test basis | Quantity restrictions and the documented API operation contract.   |

    The cart item identifier is obtained from the response of an operation that establishes or retrieves the shopping cart contents. The tester confirms that the identified item corresponds to the selected product and that the required initial quantity and subtotal are present before executing the quantity modification checks.

    If the shopping cart does not contain the required item, the intended quantity modification check cannot yet be performed under its established conditions. The tester must first establish the required starting state or record the limitation if preparation cannot be completed. An unsuccessful request caused by a missing cart item would not independently establish whether the quantity validation requirement has been satisfied.

    Since successful quantity modifications change the shopping cart state, the tester restores the initial quantity of 1 and subtotal of €20 before each independent check that requires these starting conditions.

The reliability of API testing may also depend on supporting services and external dependencies. Operations involving product availability, pricing, authentication, or checkout may require communication with other application components or external systems. Depending on the evaluation objectives, these dependencies may be available through integrated test environments or controlled substitutes. Their configuration and limitations should be understood because they may influence the behavior observed through the API and the conclusions that can be drawn from the results.

Before executing the selected checks, testers confirm that the intended API is accessible and that the execution configuration supports the required interactions. This may involve verifying the configured base URL, authentication information, network connectivity, and relevant request settings through an appropriate preliminary operation. Such verification establishes whether the environment is suitable for the intended evaluation but does not replace the functional checks associated with the selected operations.

Once the relevant interface specifications, access conditions, application states, test data, and execution configuration have been established, the tester can construct requests that exercise the selected application capabilities. Evaluating the resulting responses and observable state changes requires attention to both the information exchanged through the API and the functional outcomes associated with the invoked operations. These considerations form the basis of functional testing through the API.

## Functional Testing Through the API

**Functional testing through the API** evaluates whether exposed application operations produce the required outcomes when invoked through programmatic interfaces. These evaluations involve constructing requests under established conditions, examining the corresponding responses, and verifying observable changes in application state against expectations derived from the test basis. A successful response alone does not establish that the requested operation has been performed correctly, since the returned information and resulting application state must also satisfy the applicable functional requirements.

The scope of functional API testing extends beyond determining whether individual operations are accessible and return responses. It includes evaluating how supplied information is processed, how business rules are applied, whether calculations produce the required results, and whether operations establish or maintain the expected application state. The following table illustrates common areas of functional evaluation through an API.

| Evaluation area       | Focus of evaluation                                                        | Online shop example                                      |
| --------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------- |
| Operation behavior    | Whether exposed operations perform their intended functionality.           | Adding or removing a shopping cart item.                 |
| Resource retrieval    | Whether requested resources and associated information are returned.       | Retrieving the current shopping cart contents.           |
| Input processing      | Whether supplied values are processed according to requirements.           | Updating the quantity of a shopping cart item.           |
| Business rules        | Whether operations satisfy applicable business restrictions.                | Preventing checkout with an empty shopping cart.         |
| Calculations          | Whether calculated values correspond to established expectations.          | Calculating the subtotal for an accepted quantity.       |
| State changes         | Whether operations produce the required changes in application state.      | Removing an item from the shopping cart.                 |
| State persistence     | Whether established resource information is retained when required.        | Retrieving an updated quantity in a subsequent request. |
| Conditional behavior  | Whether operation outcomes reflect the relevant application conditions.    | Rejecting an addition when a product is unavailable.     |
| Error handling        | Whether unsuccessful operations produce the required functional responses. | Rejecting a quantity outside the permitted range.        |

These evaluation areas may be examined through the same API operation. For example, modifying a shopping cart quantity may involve processing the supplied value, applying quantity restrictions, recalculating the subtotal, updating the application state, and returning the corresponding operation result. Evaluating these characteristics requires an understanding of how requests are constructed and which information within the resulting responses provides evidence about the invoked operation.

For HTTP-based APIs, an **HTTP request** represents the communication through which a client invokes an exposed operation. Its composition depends on the operation requirements established by the API specification and may include an HTTP method, request URL, headers, parameters, and a request body. Not every operation requires all these elements, as their applicability depends on the information needed to identify the operation, establish access conditions, and provide input.

| Request component | Purpose                                                              | Illustrative example                         |
| ----------------- | -------------------------------------------------------------------- | -------------------------------------------- |
| HTTP method       | Specifies the intended HTTP operation.                               | `PATCH`                                      |
| Request URL       | Identifies the address through which the operation is accessed.       | `https://api.test.example.com/v1/cart/items/ITEM-001` |
| Path parameter    | Identifies a resource within the operation path.                     | `ITEM-001`                                   |
| Query parameter   | Supplies additional options or criteria through the request URL.     | `?limit=10`                                  |
| Request header    | Provides metadata, authentication, or content-related information.   | `Content-Type: application/json`             |
| Request body      | Supplies information required for processing the operation.           | `{"quantity": 3}`                            |

The HTTP method expresses the intended semantics of the request, while the API specification establishes how those semantics are applied to particular resources and application capabilities. The following table illustrates commonly used HTTP methods and their application within the online shop scenario.

| HTTP method | General purpose                                          | Online shop example                          |
| ----------- | -------------------------------------------------------- | -------------------------------------------- |
| GET         | Retrieve a representation of a resource.                 | Retrieve shopping cart information.          |
| POST        | Submit information for processing by the target resource. | Add a product to the shopping cart.          |
| PUT         | Create or replace the state of a target resource.         | Replace a complete customer profile.         |
| PATCH       | Apply partial modifications to a resource.                | Modify the quantity of a shopping cart item. |
| DELETE      | Request removal of the target resource association.      | Remove an item from the shopping cart.       |

Although these methods have defined HTTP semantics, the specific operation paths, required input, expected responses, and resulting application behavior must be obtained from the applicable API specification. For example, a POST request may create a resource, initiate a business operation, or perform another form of processing defined by the exposed interface.

Once a request has been submitted, the corresponding **HTTP response** provides information about how the request was handled. Depending on the operation, the response may contain an HTTP status code, response headers, and a response body containing resource information, operation results, or error details. The following diagram illustrates the relationship between request construction, operation processing, response evaluation, and verification of the resulting application state.

![Functional testing through API requests and responses](./assets/images/api_functional_request_response_testing.png)

The **HTTP status code** provides information about the result of handling an HTTP request. Status codes are organized into classes that represent different categories of responses, as illustrated in the following table.

| Status code class | General meaning       | Common examples                                               |
| ----------------- | --------------------- | ------------------------------------------------------------- |
| 1xx               | Informational         | `100 Continue`                                                |
| 2xx               | Successful            | `200 OK`, `201 Created`, `204 No Content`                      |
| 3xx               | Redirection           | `301 Moved Permanently`, `304 Not Modified`                    |
| 4xx               | Client error          | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| 5xx               | Server error          | `500 Internal Server Error`, `503 Service Unavailable`        |

The expected status code depends on the operation contract and the conditions under which the request is performed. For example, retrieving an existing shopping cart may return `200 OK`, adding a new cart item may return `201 Created`, and successfully removing an item may return `204 No Content`. These codes represent possible responses rather than mandatory outcomes for every API implementing similar functionality.

Evaluating the status code is only one part of response verification. A response containing `200 OK` may still contain incorrect product information, an incorrectly calculated subtotal, or an unexpected application-level error. Conversely, an error response may represent the expected outcome of a functional check involving invalid input or an unsupported operation. The tester therefore evaluates the status code together with the returned information and any relevant changes in application state.

!!! example "Evaluating a shopping cart quantity modification"

    Consider the shopping cart functionality of an online shop in **Build A**. The shopping cart contains an item identified as `ITEM-001`, associated with product `PROD-001`, which has a unit price of €20 and an initial quantity of 1.

    The applicable requirements establish that the permitted quantity is a whole number between 1 and 5 and that the product subtotal must equal the unit price multiplied by the accepted quantity. The illustrative API contract specifies that a successful quantity modification returns `200 OK` together with the updated item information.

    The tester submits the following request to modify the quantity to 3.

    ```http
    PATCH /v1/cart/items/ITEM-001 HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <access_token>
    Content-Type: application/json

    {
      "quantity": 3
    }
    ```

    The expected response contains the accepted quantity and corresponding product subtotal.

    ```http
    HTTP/1.1 200 OK
    Content-Type: application/json

    {
      "itemId": "ITEM-001",
      "productId": "PROD-001",
      "quantity": 3,
      "unitPrice": 20.00,
      "subtotal": 60.00,
      "currency": "EUR"
    }
    ```

    The following table illustrates the functional expectations associated with the response.

    | Evaluation area      | Expected result                                    |
    | -------------------- | -------------------------------------------------- |
    | Operation outcome    | The response status code is `200 OK`.              |
    | Item identification  | The returned item identifier is `ITEM-001`.        |
    | Product consistency  | The associated product remains `PROD-001`.         |
    | Accepted quantity    | The returned quantity is 3.                        |
    | Unit price           | The unit price remains €20.                        |
    | Subtotal calculation | The returned subtotal is €60.                      |
    | Currency consistency | The currency remains `EUR`.                        |

    The expected subtotal is calculated independently using the established unit price and requested quantity rather than being derived from the returned response. If the response contains quantity 3 but a subtotal of €40, the quantity expectation is satisfied while the calculation expectation is not, despite the successful HTTP status code.

    The tester may subsequently retrieve the shopping cart using `GET /cart` to verify whether the accepted quantity and corresponding subtotal are reflected in the observable cart state.

Constructing individual requests provides the means of exercising application functionality, but selecting meaningful input values and application conditions requires a structured approach to test design. Applying the principles established in [Test Design Fundamentals](../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), functional API checks should be derived from the applicable requirements and interface specifications rather than assumptions based on the responses currently returned by the application.

[Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md) support the selection of input values, combinations of business conditions, and application state transitions without requiring knowledge of the underlying implementation. Equivalence partitioning and boundary value analysis may be applied to numerical restrictions, decision table testing may support evaluations involving combinations of business rules, and state transition testing may guide the evaluation of operations whose availability or outcomes depend on existing resource states.

!!! example "Applying black-box testing techniques to API quantity checks"

    Continuing the shopping cart example in **Build A**, the tester evaluates the quantity modification operation using the permitted whole-number range of 1 to 5. Invalid quantities must be rejected without modifying the previously accepted quantity or corresponding subtotal.

    Applying **equivalence partitioning**, the tester identifies three partitions for whole-number quantities: values below 1, values from 1 to 5, and values above 5. Quantity 3 is selected as a representative value from the valid partition. Applying **two-value boundary value analysis**, the tester selects quantities 0 and 1 around the lower boundary and quantities 5 and 6 around the upper boundary.

    For this illustrative API, the operation contract specifies `200 OK` for accepted quantities and `422 Unprocessable Content` for quantities that violate the permitted range.

    | Initial quantity | Requested quantity | Expected status code | Expected quantity | Expected subtotal |
    | ---------------- | ------------------ | -------------------- | ----------------- | ----------------- |
    | 1                | 0                  | 422                  | 1                 | €20               |
    | 1                | 1                  | 200                  | 1                 | €20               |
    | 1                | 3                  | 200                  | 3                 | €60               |
    | 1                | 5                  | 200                  | 5                 | €100              |
    | 1                | 6                  | 422                  | 1                 | €20               |

    Before each independent check, the tester establishes the initial quantity of 1 and subtotal of €20. The selected quantity is then submitted through the quantity modification operation, and the resulting response is evaluated against the corresponding expectations.

    For example, submitting quantity 6 involves the following request.

    ```http
    PATCH /v1/cart/items/ITEM-001 HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <access_token>
    Content-Type: application/json

    {
      "quantity": 6
    }
    ```

    The illustrative API contract establishes the following expected error response.

    ```http
    HTTP/1.1 422 Unprocessable Content
    Content-Type: application/json

    {
      "code": "INVALID_QUANTITY",
      "message": "Quantity must be between 1 and 5."
    }
    ```

    The tester verifies that the request is rejected according to the specified requirements and subsequently retrieves the shopping cart to confirm that the previously accepted quantity of 1 and subtotal of €20 remain unchanged.

    If the API returns the expected error response but the subsequent retrieval reveals that quantity 6 has been applied, the error response expectation is satisfied while the application state expectation is not. The functional check therefore fails because the invalid operation has modified the shopping cart.

    These checks address the specified whole-number quantity range. Additional conditions involving missing values, null values, decimal numbers, or incorrect data types may require separate evaluations according to the request contract and applicable validation requirements.

The preceding example illustrates the importance of distinguishing between the **reported operation outcome** and the **observable application state**. While some operations return sufficient information to evaluate their immediate functional outcome, others may return only a status code, confirmation, or resource identifier. In such situations, subsequent retrieval operations may be required to determine whether the requested change has occurred and whether related information remains consistent.

!!! example "Evaluating the functional outcome of product removal"

    Consider a shopping cart in **Build A** containing one unit of product `PROD-001`, represented by cart item `ITEM-001`, with a unit price and subtotal of €20. The applicable requirements establish that removing the final item must result in an empty shopping cart, a subtotal of €0, and the inability to proceed to checkout.

    The tester submits the following request.

    ```http
    DELETE /v1/cart/items/ITEM-001 HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <access_token>
    ```

    According to the illustrative API contract, successful removal returns the following response without a response body.

    ```http
    HTTP/1.1 204 No Content
    ```

    Since the response does not contain the resulting shopping cart information, the tester retrieves the cart through a subsequent request.

    ```http
    GET /v1/cart HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <access_token>
    ```

    The expected response reflects the resulting empty shopping cart state.

    ```http
    HTTP/1.1 200 OK
    Content-Type: application/json

    {
      "items": [],
      "subtotal": 0.00,
      "currency": "EUR"
    }
    ```

    The following table illustrates the functional checks associated with the removal operation.

    | Evaluation area      | Expected observable behavior                           |
    | -------------------- | ------------------------------------------------------ |
    | Removal response     | The removal operation returns `204 No Content`.        |
    | Retrieval response   | The subsequent cart retrieval returns `200 OK`.        |
    | Product removal      | The removed item is no longer returned.                |
    | Shopping cart state  | The returned items collection is empty.                |
    | Subtotal calculation | The shopping cart subtotal is €0.                      |
    | Checkout restriction | Checkout is prevented according to the specified rule. |

    The checkout restriction requires an additional request to the relevant checkout operation. It cannot be established solely from the successful removal response or the empty collection returned by the shopping cart retrieval operation.

    If the removal operation returns `204 No Content` but the subsequent cart retrieval still contains `ITEM-001` after the change is expected to have completed, the observed application state does not satisfy the removal requirement.

When evaluating operations that require time to complete, testers must also distinguish between the acceptance of a request and the completion of the requested operation. For example, a response containing `202 Accepted` indicates that a request has been accepted for processing but does not establish that processing has completed successfully. Where asynchronous processing or delayed state updates are supported, the tester evaluates completion through the mechanisms and timing conditions defined by the applicable requirements, such as retrieving an operation status or examining the affected resource after processing.

Functional API checks may be documented as individual test cases containing the required starting conditions, request information, expected responses, and subsequent state verification steps. For recurring functional characteristics, [Checklist-Based Testing](../../test_case_design/experience_based_testing_techniques/experience_based_testing_techniques.md#checklist-based-testing) may provide a less detailed execution guide where the required operations and expectations are already established. Both manual and automated execution can support these evaluations, with automated checks particularly useful for repeatedly evaluating established request and response expectations across application versions.

Although functional testing establishes whether exposed operations produce the required outcomes, the correctness of these outcomes does not necessarily establish that the exchanged information conforms to the defined interface contract. For example, an API may calculate a shopping cart subtotal correctly but return it using an unexpected data type, omit a required resource identifier, or accept input that violates the specified request structure. Such discrepancies may affect applications and components that depend on the defined interface, even when the underlying business operation succeeds. Evaluating these characteristics requires examining the structural requirements, data constraints, and validation rules governing API communication.

## API Contract and Validation Testing

**API contract testing** evaluates whether the behavior of an exposed interface and the information exchanged through it conform to the agreed interface specifications. An **API contract** establishes the expectations governing communication between an API provider and its consumers, including available operations, supported methods, required input, response structures, data types, and error responses. These expectations enable software components and systems to interact through the interface without requiring knowledge of its underlying implementation.

While functional testing primarily examines whether operations produce the required application outcomes, contract testing examines whether those operations can be invoked and their results interpreted according to the defined interface expectations. For example, a shopping cart operation may correctly calculate a product subtotal but return it as a string instead of the numerical value specified by the contract. Although the calculation itself is correct, the returned representation may prevent consuming applications from processing the information as intended.

The following table illustrates common characteristics established by an API contract and their corresponding evaluation objectives.

| Contract characteristic | Focus of evaluation                                                           | Online shop example                                      |
| ----------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------- |
| Operation availability  | Whether documented operations are accessible under the required conditions.    | Accessing the documented shopping cart operation.         |
| Supported methods       | Whether operations support the specified HTTP methods.                        | Using PATCH to modify a shopping cart item.               |
| Request parameters      | Whether required and optional parameters are handled as specified.             | Providing the identifier of an existing cart item.        |
| Request structure       | Whether supplied information conforms to the defined request structure.        | Submitting a quantity within a JSON request body.         |
| Response structure      | Whether returned information conforms to the defined response structure.       | Returning the required shopping cart item properties.     |
| Data types              | Whether supplied and returned values use the specified data types.             | Representing the product quantity as an integer.          |
| Required properties     | Whether mandatory information is present where required.                       | Returning the identifier of the modified cart item.       |
| Data constraints        | Whether values satisfy the restrictions established by the contract.           | Accepting quantities within the permitted range.          |
| Content types           | Whether exchanged representations use the supported media types.               | Returning information as `application/json`.              |
| Status codes            | Whether operation outcomes are represented by the specified HTTP status codes. | Returning `422` for a quantity outside the allowed range. |
| Error structures        | Whether error responses contain the required information and structure.        | Returning an error code and explanatory message.          |

The API contract may be established through interface documentation, integration specifications, and machine-readable descriptions such as an OpenAPI specification. For HTTP-based APIs exchanging JSON information, schemas can describe the expected structure of request and response bodies, including their properties, data types, required values, and applicable constraints. Such descriptions provide a structured basis for evaluating exchanged information and may also support automated contract verification.

A **schema** defines the structural characteristics and constraints of a data representation. Depending on the applicable specification, it may establish whether a value must be an object, array, string, integer, number, boolean, or null, as well as which properties are required and which restrictions apply to their values. The following table illustrates common schema characteristics.

| Schema characteristic | Purpose                                                     | Illustrative example                 |
| --------------------- | ----------------------------------------------------------- | ------------------------------------ |
| Data type             | Defines the permitted type of a value.                       | `quantity` must be an integer.       |
| Required property     | Establishes that a property must be present.                 | `itemId` must be included.            |
| Optional property     | Allows a property to be omitted.                             | `description` may be omitted.        |
| Numerical constraint  | Restricts the permitted numerical values.                    | `quantity` must be between 1 and 5.  |
| Length constraint     | Restricts the length of a string or the size of a collection. | A product name has a maximum length. |
| Enumeration           | Restricts a value to a defined set of permitted values.      | `currency` must be `EUR` or `USD`.    |
| Pattern constraint    | Restricts a string to a specified pattern.                   | An item identifier follows a pattern. |
| Null allowance        | Establishes whether a null value is permitted.               | `description` may contain `null`.    |
| Nested structure      | Defines the structure of contained objects or arrays.        | A cart contains an array of items.    |
| Additional properties | Establishes whether undeclared properties are permitted.     | Unexpected properties are prohibited. |

The distinction between required, optional, and nullable properties is particularly important when evaluating structured information. A required property must be present, but its value may be null if the schema permits it. An optional property may be omitted, but when present, its value must satisfy the applicable constraints. Consequently, an omitted property, a property containing null, and a property containing an empty value represent different conditions and should not automatically be treated as equivalent.

!!! example "Examining the request contract for shopping cart quantity modification"

    Consider the quantity modification operation introduced for the online shop in **Build A**.

    `PATCH /cart/items/{itemId}`

    The illustrative API contract establishes that the request body must contain a quantity represented as an integer between 1 and 5. The request body must not contain additional properties.

    The following JSON Schema extract describes these requirements.

    ```json
    {
      "type": "object",
      "properties": {
        "quantity": {
          "type": "integer",
          "minimum": 1,
          "maximum": 5
        }
      },
      "required": ["quantity"],
      "additionalProperties": false
    }
    ```

    The following request body conforms to the defined schema.

    ```json
    {
      "quantity": 3
    }
    ```

    In contrast, the following request body does not conform to the schema because the quantity is represented as a string rather than an integer.

    ```json
    {
      "quantity": "3"
    }
    ```

    Although the string `"3"` represents a numerical value that could potentially be converted into an integer, the supplied representation does not satisfy the defined request contract. Whether such input should be rejected or converted must be established by the applicable interface and validation requirements rather than assumed by the tester.

    For this illustrative API, automatic conversion of incorrectly typed quantity values is not permitted.

While request schemas establish the information that consumers are expected to supply, response schemas establish the information that consumers can expect to receive. Evaluating response conformity therefore involves examining not only the presence of returned information but also its representation, structure, and applicable constraints. A response may contain the correct business values while violating structural expectations, or it may conform to the defined schema while containing functionally incorrect values.

!!! example "Evaluating the response contract for shopping cart quantity modification"

    Continuing the quantity modification example in **Build A**, the illustrative API contract establishes that a successful operation returns `200 OK` together with the updated shopping cart item information.

    The following JSON Schema extract describes the expected response body.

    ```json
    {
      "type": "object",
      "properties": {
        "itemId": {
          "type": "string"
        },
        "productId": {
          "type": "string"
        },
        "quantity": {
          "type": "integer",
          "minimum": 1,
          "maximum": 5
        },
        "unitPrice": {
          "type": "number",
          "minimum": 0
        },
        "subtotal": {
          "type": "number",
          "minimum": 0
        },
        "currency": {
          "type": "string",
          "enum": ["EUR"]
        }
      },
      "required": [
        "itemId",
        "productId",
        "quantity",
        "unitPrice",
        "subtotal",
        "currency"
      ],
      "additionalProperties": false
    }
    ```

    After requesting a quantity modification from 1 to 3, the expected response contains the following information.

    ```json
    {
      "itemId": "ITEM-001",
      "productId": "PROD-001",
      "quantity": 3,
      "unitPrice": 20.00,
      "subtotal": 60.00,
      "currency": "EUR"
    }
    ```

    The following table illustrates possible variations of the returned information and their relationship to the defined response schema.

    | Response variation          | Contract evaluation | Reason                                           |
    | --------------------------- | ------------------- | ------------------------------------------------ |
    | `"quantity": 3`             | Conforms            | The value is an integer within the allowed range. |
    | `"quantity": "3"`           | Does not conform    | The value is represented as a string.             |
    | `"quantity": 6`             | Does not conform    | The value exceeds the permitted maximum.          |
    | `"subtotal": "60.00"`       | Does not conform    | The subtotal is represented as a string.          |
    | `"currency": "USD"`         | Does not conform    | The value is outside the permitted enumeration.   |
    | `"itemId"` omitted          | Does not conform    | A required property is missing.                   |
    | `"discount": 5.00` included | Does not conform    | Additional properties are not permitted.          |
    | `"subtotal": 40.00`         | Conforms            | The value satisfies the defined schema constraints. |

    The final variation illustrates a limitation of schema verification. Although a subtotal of €40 satisfies the structural and numerical constraints of the schema, it does not satisfy the functional requirement that the subtotal must equal the unit price multiplied by the accepted quantity.

    Consequently, the response may conform to the defined schema while failing the functional evaluation.

Schema conformity and functional correctness therefore represent complementary evaluation objectives. As illustrated in the following diagram, an API response can satisfy both sets of expectations, violate either of them independently, or violate both. Evaluating these characteristics together provides a more complete understanding of whether an operation produces the required outcome and communicates that outcome through the expected representation.

![Relationship between API contract conformity and functional correctness](./assets/images/api_contract_and_functional_correctness.png)

Although schemas provide a basis for identifying whether information conforms to defined structural requirements, they do not independently establish how an application handles information that violates those requirements. **API validation testing** examines whether supplied information is accepted, rejected, or otherwise processed according to the applicable validation rules. These evaluations may concern the syntax and structure of requests, constraints associated with individual values, relationships between supplied values, and business conditions that determine whether an operation is permitted.

| Validation area       | Focus of evaluation                                                     | Online shop example                                    |
| --------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------ |
| Syntax validation     | Whether the supplied representation is syntactically valid.              | Submitting malformed JSON.                             |
| Structure validation  | Whether the supplied information follows the required structure.         | Submitting a request without the quantity property.     |
| Data type validation  | Whether supplied values use the permitted data types.                    | Submitting a string instead of an integer.              |
| Constraint validation | Whether supplied values satisfy defined restrictions.                    | Submitting a quantity greater than 5.                  |
| Format validation     | Whether supplied values follow the required representation or pattern.   | Submitting an incorrectly formatted item identifier.    |
| Relationship validation | Whether related values satisfy applicable consistency requirements.    | Providing a quantity incompatible with another value.  |
| Business validation   | Whether supplied information satisfies applicable business conditions.   | Requesting more units than are available in stock.      |

These validation areas may overlap because the same restriction can be represented in both an interface schema and a functional requirement. For example, the permitted quantity range of 1 to 5 may be expressed through numerical schema constraints while also representing a business restriction. The distinction lies in the evaluation objective: schema verification determines whether the supplied value conforms to the defined representation and constraints, whereas validation testing determines whether the application handles that value as required.

Applying the principles established in [Test Design Fundamentals](../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), validation checks should be derived from the applicable interface specifications and requirements. [Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md) support the selection of valid and invalid input conditions, boundary values, and combinations of related information. In addition to numerical boundaries, API validation checks may examine missing properties, unexpected properties, incorrect data types, null values, empty values, and malformed representations.

!!! example "Evaluating request validation for shopping cart quantity modification"

    Consider the quantity modification operation in **Build A**, with an initial accepted quantity of 1 and a product subtotal of €20. The request contract requires a JSON object containing an integer quantity between 1 and 5, prohibits additional properties, and does not permit automatic conversion of incorrectly typed values.

    For this illustrative API, the operation contract establishes the following response expectations.

    | Request condition                          | Expected status code        |
    | ------------------------------------------ | --------------------------- |
    | Valid request satisfying the requirements. | `200 OK`                    |
    | Syntactically malformed JSON.              | `400 Bad Request`           |
    | Unsupported request media type.            | `415 Unsupported Media Type` |
    | Valid JSON violating the request schema.   | `422 Unprocessable Content` |

    Based on these expectations, the tester prepares the following validation checks.

    | Request body                           | Validation condition  | Expected status code | Expected quantity |
    | -------------------------------------- | --------------------- | -------------------- | ----------------- |
    | `{"quantity": 3}`                      | Valid input           | 200                  | 3                 |
    | `{}`                                   | Missing property      | 422                  | 1                 |
    | `{"quantity": null}`                   | Null value            | 422                  | 1                 |
    | `{"quantity": ""}`                     | Empty string          | 422                  | 1                 |
    | `{"quantity": "3"}`                    | Incorrect data type   | 422                  | 1                 |
    | `{"quantity": 2.5}`                    | Non-integer value     | 422                  | 1                 |
    | `{"quantity": true}`                   | Boolean value         | 422                  | 1                 |
    | `{"quantity": [3]}`                    | Array value           | 422                  | 1                 |
    | `{"quantity": 0}`                      | Below minimum         | 422                  | 1                 |
    | `{"quantity": 6}`                      | Above maximum         | 422                  | 1                 |
    | `{"quantity": 3, "unitPrice": 1}`       | Additional property   | 422                  | 1                 |
    | `{"quantity": }`                       | Malformed JSON        | 400                  | 1                 |

    Each check is performed independently with the initial quantity restored to 1 and the subtotal restored to €20. Unless otherwise specified, requests use the supported `application/json` media type and valid authentication information.

    For unsuccessful requests, the tester verifies the expected status code and applicable error response, then retrieves the shopping cart to confirm that the previously accepted quantity and subtotal remain unchanged.

    The selected conditions extend the numerical boundary checks established in functional testing by examining different representations and structural violations of the request contract.

    The expected status codes represent decisions established by the illustrative API contract. Other APIs may use different status codes or validation responses for comparable conditions.

When an API rejects supplied information, the resulting error response forms part of the interface contract. Consumers may depend on error codes, explanatory messages, affected property identifiers, or other structured information to determine how an unsuccessful operation should be handled. Evaluating error responses therefore involves examining whether the returned information conforms to the applicable error contract and accurately represents the condition that caused the operation to be rejected.

!!! example "Evaluating the error response contract"

    Continuing the shopping cart example, the tester submits the following request body.

    ```json
    {
      "quantity": "3"
    }
    ```

    The illustrative API contract establishes that an incorrectly typed quantity must be rejected with `422 Unprocessable Content` and a structured error response containing an error code and explanatory message.

    ```http
    HTTP/1.1 422 Unprocessable Content
    Content-Type: application/json

    {
      "code": "INVALID_QUANTITY_TYPE",
      "message": "Quantity must be an integer."
    }
    ```

    The following table illustrates the expectations associated with the error response.

    | Evaluation area    | Expected observable behavior                             |
    | ------------------ | -------------------------------------------------------- |
    | Status code        | The response returns `422 Unprocessable Content`.         |
    | Content type       | The response uses `application/json`.                     |
    | Error structure    | The required `code` and `message` properties are present. |
    | Error code         | The returned code is `INVALID_QUANTITY_TYPE`.             |
    | Error information  | The message identifies the incorrect quantity data type.   |
    | Application state  | The previously accepted quantity and subtotal are retained. |

    If the API returns the expected status code but omits the required error code, the rejection expectation may be satisfied while the error response contract is violated. Conversely, if the error response conforms to the contract but the shopping cart state has been modified, the validation behavior does not satisfy the applicable functional requirements.

    Exact message wording should be evaluated only when it is established as part of the contract or another applicable requirement. Otherwise, the evaluation may focus on whether the returned information communicates the required meaning.

API contracts may evolve as application functionality and integration requirements change. Introducing a new required request property, removing a required response property, changing a data type, or modifying established error codes may affect consumers that depend on the previous contract. Whether such changes are compatible depends on the existing interface guarantees, versioning approach, and assumptions that consumers are permitted to make. For example, introducing an additional response property may be acceptable for consumers designed to tolerate additional information but incompatible with a contract that explicitly prohibits undeclared properties.

Where compatibility with an established interface version is required, contract checks can be repeated across application builds to identify changes that violate existing expectations. These evaluations contribute to [Regression Testing](../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md#regression-testing) by examining whether modifications to the application or its interface have affected previously established communication behavior.

Contract and validation checks may be performed through manual inspection of requests and responses or supported by automated schema verification and assertions. Automated schema verification can efficiently identify structural discrepancies, but it does not replace evaluations of business rules, calculated values, application state, or other expectations that are not expressed by the schema. Similarly, verifying that a provider conforms to a documented contract does not independently establish that every consuming application can correctly use the interface. Where consumer-specific expectations are relevant, additional contract or integration checks may be required.

Although contract and validation testing establishes whether operations exchange and process information according to defined expectations, conforming input does not necessarily mean that the requesting identity is permitted to invoke the operation or access the affected resource. For example, a quantity modification request may satisfy every structural and numerical constraint while targeting a shopping cart belonging to another customer. Evaluating such conditions requires examining how the API establishes the identity of the requesting party and enforces the permissions and access restrictions associated with that identity.

## Authentication and Authorization Testing

**Authentication and authorization testing** through an API evaluates whether exposed operations and resources are accessible according to the established identity verification requirements, permissions, and access restrictions. These evaluations are particularly important because API operations may be invoked directly without interacting with the user interface. Restrictions implemented only through interface controls, such as hiding or disabling an action, do not independently establish that the corresponding API operation is protected against unauthorized access.

**Authentication** concerns establishing the identity of the requesting party, which may be a user, application, or another system. **Authorization** concerns determining whether that party is permitted to invoke a particular operation or access a particular resource. Successful authentication does not necessarily establish authorization, since an authenticated identity may have restricted permissions or may only be permitted to access resources associated with that identity.

| Access control characteristic | Focus of evaluation                                      | Online shop example                                      |
| ----------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| Authentication                | Whether the requesting identity is established correctly. | Accessing a shopping cart using valid credentials.       |
| Operation authorization       | Whether the identity may invoke a particular operation.   | Allowing a customer to modify shopping cart quantities.  |
| Resource authorization        | Whether the identity may access a particular resource.    | Restricting access to another customer's shopping cart.  |
| Role-based authorization      | Whether access corresponds to the assigned role.          | Restricting administrative operations to administrators. |
| Permission-based authorization | Whether access corresponds to assigned permissions.       | Restricting product modification to permitted accounts.  |

The applicable access control requirements determine how authentication and authorization are performed and which conditions must be evaluated. As illustrated in the following diagram, a request to a protected API operation may require both successful authentication and authorization before the requested functionality can be accessed. A request may be rejected because the requesting identity cannot be established or because the established identity lacks the required access rights.

![Authentication and authorization in API testing](./assets/images/api_authentication_and_authorization.png)

This relationship represents a conceptual distinction between identity verification and access control rather than a prescribed implementation sequence. The mechanisms responsible for these decisions may be distributed across different architectural elements, including API gateways, authentication services, and application components.

APIs may support different **authentication mechanisms** depending on their intended consumers, architecture, and security requirements. These mechanisms establish how authentication information is supplied and evaluated when accessing protected operations.

| Authentication mechanism | General characteristics                                                         |
| ------------------------ | ------------------------------------------------------------------------------- |
| HTTP Basic authentication | Supplies encoded credentials through the HTTP Authorization header.              |
| API key                   | Supplies a key associated with an authorized consumer or application.             |
| Bearer token              | Supplies an access token whose possession permits its use under defined conditions. |
| Session-based authentication | Uses an established session, commonly identified through a session cookie.     |
| Certificate-based authentication | Uses digital certificates to establish the identity of a communicating party. |

These mechanisms are illustrative rather than exhaustive and do not necessarily establish the same type of identity. For example, an API key may identify a consuming application rather than an individual user. Similarly, a bearer token may be issued through an OAuth 2.0 authorization process, while the authentication of an individual user may involve additional mechanisms. The tester should derive the expected authentication behavior from the mechanism and requirements applicable to the selected API.

For APIs using bearer tokens, authentication information is commonly supplied through the HTTP `Authorization` header.

```http
Authorization: Bearer <access_token>
```

The `<access_token>` placeholder represents a token obtained through the authentication or authorization mechanism supported by the application. The presence of this header does not independently establish that the supplied token is valid or that it grants the permissions required for the requested operation.

Evaluating authentication behavior involves establishing different conditions under which protected operations are accessed and examining whether the API accepts or rejects requests according to the applicable requirements. These conditions may concern the presence, validity, expiration, or continued acceptance of authentication information.

| Authentication condition | Focus of evaluation                                                    |
| ------------------------ | ---------------------------------------------------------------------- |
| Valid credentials        | Whether valid authentication information is accepted.                   |
| Missing credentials      | Whether protected operations reject unauthenticated requests.           |
| Invalid credentials      | Whether unrecognized or invalid authentication information is rejected. |
| Malformed credentials    | Whether incorrectly represented authentication information is handled.  |
| Expired credentials      | Whether credentials with an expired validity period are rejected.       |
| Revoked credentials      | Whether revoked authentication information is rejected when required.   |
| Invalidated session      | Whether access is restricted following session invalidation.            |

Not every condition applies to every authentication mechanism. For example, expiration checks are relevant when credentials have a defined validity period, while revocation checks depend on the supported revocation mechanism and its specified behavior. The tester must establish these conditions deliberately rather than assume that a credential is expired, revoked, or otherwise invalid based solely on the response returned by the API.

!!! example "Evaluating authentication for shopping cart retrieval"

    Consider the shopping cart functionality of an online shop in **Build A**. The illustrative API contract establishes that retrieving shopping cart information requires a valid bearer access token associated with an approved customer account.

    The tester submits the following request using valid authentication information.

    ```http
    GET /v1/cart HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <valid_access_token>
    ```

    Under the established conditions, the API is expected to return `200 OK` together with the shopping cart information associated with the authenticated customer.

    To evaluate access without authentication information, the tester submits the same request without the Authorization header.

    ```http
    GET /v1/cart HTTP/1.1
    Host: api.test.example.com
    ```

    The illustrative API contract establishes the following expected response.

    ```http
    HTTP/1.1 401 Unauthorized
    WWW-Authenticate: Bearer
    Content-Type: application/json

    {
      "code": "AUTHENTICATION_REQUIRED",
      "message": "Authentication is required."
    }
    ```

    Based on the supported authentication mechanism, the tester prepares the following checks.

    | Authentication condition | Expected status code | Expected observable behavior                       |
    | ------------------------ | -------------------- | -------------------------------------------------- |
    | Valid access token       | 200                  | The customer's shopping cart information is returned. |
    | Missing access token     | 401                  | Access is denied and authentication is requested.  |
    | Invalid access token     | 401                  | Access is denied according to the contract.        |
    | Expired access token     | 401                  | Access is denied because the token is no longer valid. |
    | Revoked access token     | 401                  | Access is denied following effective revocation.  |

    The revocation check applies only if token revocation is supported and the specified conditions for effective revocation have been established.

    For unsuccessful requests, the tester evaluates the expected status code, authentication challenge, applicable error response, and absence of protected shopping cart information.

    If a request without authentication information returns `401 Unauthorized` but also contains the customer's shopping cart contents, the expected status code is returned while the access restriction is not effectively enforced.

Once authentication has been established, the evaluation extends to the permissions associated with the requesting identity. **Authorization testing** examines whether access to operations, resources, and information is granted or denied according to the applicable access control requirements. These evaluations require suitable identities with known roles, permissions, resource relationships, and other conditions that influence access decisions.

Authorization may depend on several characteristics rather than solely on the role assigned to an account. For example, two customers may have identical permissions to modify shopping cart items but may only exercise those permissions against items belonging to their respective shopping carts.

| Authorization characteristic | Focus of evaluation                                                        | Online shop example                                       |
| ---------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------- |
| Role                         | Whether operations are accessible to identities with the required role.    | Restricting administrative operations to administrators.  |
| Permission                   | Whether the identity possesses the required access rights.                  | Allowing product modification only with the required permission. |
| Resource ownership           | Whether access is restricted according to resource ownership.              | Allowing customers to modify only their own cart items.    |
| Resource relationship        | Whether access depends on an established relationship with the resource.    | Allowing customers to retrieve their associated orders.    |
| Property-level access        | Whether particular resource properties may be retrieved or modified.       | Preventing customers from directly modifying product prices. |
| Conditional access           | Whether access reflects additional conditions established by requirements.   | Restricting checkout operations to eligible accounts.     |

The distinction between **horizontal** and **vertical** access restrictions provides a useful perspective when designing authorization checks. Horizontal access restrictions concern access between identities with comparable privilege levels, such as preventing one customer from accessing another customer's resources. Vertical access restrictions concern access between different privilege levels, such as preventing a customer from invoking operations reserved for administrators. Both perspectives may be relevant even when the requesting identities have been successfully authenticated.

!!! example "Evaluating authorization across customer shopping carts"

    Consider two approved customer accounts in **Build A**, each associated with its own shopping cart. Both accounts have permission to retrieve their own shopping cart and modify the quantities of their own cart items.

    The tester establishes the following resource relationships.

    | Customer account | Assigned role | Owned cart item | Initial quantity | Initial subtotal |
    | ---------------- | ------------- | --------------- | ---------------- | ---------------- |
    | `CUSTOMER-001`   | Customer      | `ITEM-001`      | 1                | €20              |
    | `CUSTOMER-002`   | Customer      | `ITEM-002`      | 1                | €20              |

    Both cart items are associated with product `PROD-001`, which has a unit price of €20 and sufficient stock to support the permitted quantity range of 1 to 5.

    The tester first establishes the permitted access condition by submitting a quantity modification request using the access token associated with `CUSTOMER-001` and the identifier of its own cart item.

    ```http
    PATCH /v1/cart/items/ITEM-001 HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <customer_001_access_token>
    Content-Type: application/json

    {
      "quantity": 3
    }
    ```

    The operation is expected to return `200 OK`, with the accepted quantity updated to 3 and the product subtotal updated to €60.

    After restoring the required initial state, the tester evaluates the restricted access condition by submitting a structurally equivalent request targeting the cart item associated with `CUSTOMER-002`, while retaining the authentication information of `CUSTOMER-001`.

    ```http
    PATCH /v1/cart/items/ITEM-002 HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <customer_001_access_token>
    Content-Type: application/json

    {
      "quantity": 3
    }
    ```

    The supplied quantity satisfies the functional and structural requirements, and the requesting customer is successfully authenticated. However, the requesting customer is not authorized to modify the selected cart item.

    For this illustrative API, the operation contract establishes the following expected response.

    ```http
    HTTP/1.1 403 Forbidden
    Content-Type: application/json

    {
      "code": "ACCESS_DENIED",
      "message": "Access to the requested resource is denied."
    }
    ```

    The tester subsequently retrieves the shopping cart of `CUSTOMER-002` using that customer's own authorized access token to verify that the restricted operation has not modified its contents.

    The following table summarizes the selected authorization checks.

    | Requesting identity | Target cart item | Access condition | Expected status code | Expected target quantity |
    | ------------------- | ---------------- | ---------------- | -------------------- | ------------------------ |
    | `CUSTOMER-001`      | `ITEM-001`       | Permitted        | 200                  | 3                        |
    | `CUSTOMER-001`      | `ITEM-002`       | Restricted       | 403                  | 1                        |
    | `CUSTOMER-002`      | `ITEM-002`       | Permitted        | 200                  | 3                        |
    | `CUSTOMER-002`      | `ITEM-001`       | Restricted       | 403                  | 1                        |

    Each check is performed independently with the required initial resource states restored.

    If a restricted request returns `403 Forbidden` but the targeted cart item is subsequently found to contain quantity 3, the expected rejection response has been returned while the authorization restriction has not been effectively enforced.

    These checks examine horizontal access restrictions because both requesting identities have the same assigned role but different resource ownership relationships.

Evaluating resource ownership alone does not establish that restrictions associated with roles and permissions are correctly enforced. Where an API exposes operations intended for different categories of users or consuming applications, authorization checks may also examine whether identities with lower privilege levels can access functionality reserved for identities with higher privilege levels.

Applying the principles established in [Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md), combinations of identities, permissions, operations, and resource relationships may be represented through decision tables or access control matrices. These representations support the systematic selection of permitted and restricted access conditions without requiring knowledge of how authorization decisions are implemented.

!!! example "Establishing an access control matrix for online shop operations"

    In addition to customer shopping cart operations, assume that the illustrative online shop exposes administrative operations for managing product information.

    The applicable access control requirements establish that customers may access and modify their own shopping carts, while product administrators may retrieve and modify product information. Product administrators are not automatically permitted to access customer shopping carts.

    Based on these requirements, the tester establishes the following access control matrix.

    | API operation                      | Unauthenticated identity | Customer owning resource | Other customer | Product administrator |
    | ---------------------------------- | ------------------------ | ------------------------ | -------------- | --------------------- |
    | Retrieve public product information | Permitted               | Permitted                | Permitted      | Permitted             |
    | Retrieve customer cart item        | Restricted               | Permitted                | Restricted     | Restricted            |
    | Modify customer cart item          | Restricted               | Permitted                | Restricted     | Restricted            |
    | Remove customer cart item          | Restricted               | Permitted                | Restricted     | Restricted            |
    | Create a product                   | Restricted               | Restricted               | Restricted     | Permitted             |
    | Modify product information         | Restricted               | Restricted               | Restricted     | Permitted             |
    | Remove a product                   | Restricted               | Restricted               | Restricted     | Permitted             |

    The matrix establishes the expected access decisions for the selected operations and identities. Individual test cases must additionally define the applicable authentication information, operation paths, target resources, request data, expected responses, and state verification requirements.

    Permitted access checks should use valid requests and suitable application conditions to demonstrate that the authorized operation can be performed. Restricted access checks should establish equivalent functional conditions wherever possible so that rejection can be meaningfully evaluated against the intended access restriction.

    The assigned administrator role does not imply unrestricted access to every application capability. Its permissions are limited to those established by the applicable access control requirements.

For HTTP-based APIs, authentication and authorization failures are commonly represented through status codes such as `401 Unauthorized` and `403 Forbidden`. Despite the wording of `401 Unauthorized`, this status code concerns the absence of valid authentication credentials for the requested resource. A `403 Forbidden` response indicates that the server understands the request but refuses to fulfill it. An API may also return `404 Not Found` for a restricted resource when its access control requirements intentionally prevent disclosure of that resource's existence.

| Status code        | General meaning                                                   |
| ------------------ | ----------------------------------------------------------------- |
| `401 Unauthorized` | The request lacks valid authentication credentials for the resource. |
| `403 Forbidden`    | The server refuses to fulfill the understood request.              |
| `404 Not Found`    | The resource is not found or its existence is not disclosed.       |

The expected response must be derived from the applicable API contract and access control requirements. Testers should not automatically interpret a `404 Not Found` response as evidence that the resource does not exist or a `403 Forbidden` response as evidence that the supplied credentials have been successfully authenticated. The established test conditions and accompanying observations provide the basis for determining whether the intended access restriction has been satisfied.

Authentication and authorization evaluations must therefore consider more than the returned status code. Depending on the selected operation, testers may need to verify that protected information has not been disclosed, restricted properties have not been returned, and unauthorized modifications have not affected the application state. Error responses should also be examined against the applicable requirements to determine whether they disclose information that the requesting identity is not permitted to obtain.

These evaluations contribute to the assessment of application security through exposed interfaces, but they do not independently establish that the API satisfies all applicable security requirements. Broader security testing may examine additional characteristics of authentication mechanisms, credential management, session handling, communication protection, and other security-related behavior. Such evaluations require appropriate expertise, controlled environments, and an explicitly authorized testing scope. Test accounts, credentials, and protected resource information should be handled according to the applicable security and data protection requirements throughout preparation, execution, and result recording.

Although authentication and authorization checks may establish whether individual operations are accessible under specified conditions, application functionality frequently involves sequences of related operations in which resource identifiers, accepted values, access conditions, and application states influence subsequent requests. For example, a customer may add a product to a shopping cart, modify its quantity, retrieve the updated cart, and request checkout review information. Evaluating these operations independently does not necessarily establish that their outcomes remain consistent when they are performed as part of a connected sequence. Testing API workflows and state changes therefore extends the evaluation to the relationships and dependencies between operations.

## Testing API Workflows and State Changes

An **API workflow** is a sequence of related operations through which an application capability or business objective is exercised. Its scope may be limited to operations associated with a single resource or extend across multiple resources, application capabilities, and integrated services. Testing API workflows involves evaluating whether the outcomes of individual operations establish the conditions required for subsequent operations and whether relevant information and application states remain consistent throughout the sequence.

Unlike independent operation checks, workflow checks may involve dependencies between requests. Information returned by one operation, such as a resource identifier, accepted value, or operation status, may be required to construct a subsequent request. Similarly, a successful operation may establish an application state that determines whether another operation is available or how it should behave. The following table illustrates common dependencies within API workflows.

| Workflow dependency    | Description                                                            | Online shop example                                      |
| ---------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------- |
| Resource dependency    | A subsequent operation requires a resource established earlier.        | Modifying a previously added shopping cart item.         |
| Data dependency        | Information returned by one operation is required by another.           | Using a returned cart item identifier in a request.      |
| State dependency       | An operation requires a particular application or resource state.      | Accessing checkout review with a non-empty cart.         |
| Access dependency      | Subsequent operations require established access conditions.            | Using an access token associated with the cart owner.    |
| Operation dependency   | An operation depends on the successful completion of another.          | Retrieving updated cart information after modification.  |
| Consistency dependency | Information established earlier must remain consistent across operations. | Retaining the accepted quantity when accessing checkout. |

These dependencies may coexist within the same workflow. For example, modifying a shopping cart item requires an existing item, its identifier, suitable authentication information, and permission to modify the associated resource. Accessing checkout review may subsequently depend on the resulting cart state and the consistency of the information established by preceding operations.

Designing workflow checks therefore involves identifying the intended objective, required starting conditions, operation sequence, dependencies, and expected intermediate and final outcomes. Depending on the applicable requirements and product risks, testers may examine different workflow variations.

| Workflow variation        | Focus of evaluation                                                       | Online shop example                                          |
| ------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Happy path                | Progression through related operations under the required conditions.      | Adding a product, modifying its quantity, and accessing checkout. |
| Alternative path          | Supported variations in the sequence of operations.                       | Modifying the cart again after retrieving checkout review.   |
| Validation path           | Workflow behavior following the rejection of invalid input.               | Submitting an invalid quantity before submitting a valid one. |
| Interruption and recovery | Retention or restoration of relevant state following an interruption.     | Continuing cart operations after re-establishing access.      |
| Exception path            | Workflow behavior when an unexpected condition prevents normal progression. | A selected product becoming unavailable before checkout.     |

These variations are illustrative rather than a fixed classification. The **happy path** concerns the progression of supported operations under valid conditions, whereas other workflows may be intended to prevent progression, preserve an established state, or enable recovery. The expected outcome of a workflow is therefore determined by its objective rather than by whether every request returns a successful HTTP status code.

Testers establish **checkpoints** at important points within the workflow to evaluate the responses and application states associated with individual operations. These checkpoints enable the tester to determine whether the required conditions have been established for subsequent operations and whether information from preceding operations remains consistent.

| Checkpoint characteristic | Focus of evaluation                                                            |
| ------------------------- | ------------------------------------------------------------------------------ |
| Operation outcome         | Whether the preceding operation has produced the required result.              |
| Response information      | Whether the returned information satisfies the applicable expectations.        |
| Resource identification   | Whether identifiers refer to the intended resources.                           |
| Application state         | Whether the expected state has been established following the operation.       |
| Information consistency   | Whether relevant information remains consistent with previously accepted values. |
| Subsequent operation      | Whether the conditions required for subsequent operations are satisfied.       |
| Workflow completion       | Whether the intended objective of the selected workflow has been achieved.      |

Establishing checkpoints throughout a workflow enables testers to identify where observed behavior first differs from the expected progression rather than evaluating only the final response. As illustrated in the following diagram, information and application states established through earlier operations may influence subsequent requests, while checkpoints provide opportunities to evaluate the resulting behavior and determine whether meaningful continuation remains possible.

![Evaluating dependencies and checkpoints within an API workflow](./assets/images/api_testing_workflow_and_checkpoints.png)

Because API operations may be dependent, a failed checkpoint can prevent meaningful evaluation of subsequent operations. If a product addition fails and no cart item identifier is returned, the intended quantity modification cannot be performed against that item. Conversely, an incorrect response content type may not prevent subsequent operations if the required resource and application state have been established and the necessary information remains accessible. The tester records the discrepancy and determines whether the remaining checks still have valid conditions. Establishing a missing resource or state separately may enable individual operation checks, but it cannot demonstrate that the original workflow succeeded.

!!! example "Following the happy path from product addition to checkout review"

    Consider the online shop in **Build A**. The tester establishes an empty shopping cart, valid authentication information for an approved customer account eligible for checkout, and an available product identified as `PROD-001` with a unit price of €20. Sufficient stock is available to support the permitted quantity range of 1 to 5.

    The objective is to retrieve checkout review information containing the selected product, accepted quantity, and corresponding product subtotal after performing the required shopping cart operations.

    The illustrative API contract establishes the following workflow expectations.

    | Checkpoint | API operation                | Expected status code | Expected observable behavior                           |
    | ---------- | ---------------------------- | -------------------- | ------------------------------------------------------ |
    | 1          | `POST /cart/items`           | 201                  | The product is added with quantity 1 and subtotal €20. |
    | 2          | `PATCH /cart/items/{itemId}` | 200                  | The accepted quantity is 3 and the subtotal is €60.    |
    | 3          | `GET /cart`                  | 200                  | The cart contains the updated quantity and subtotal.   |
    | 4          | `GET /checkout/review`       | 200                  | The selected product, quantity, and subtotal are retained. |

    At checkpoint 1, the tester submits the following request to add the selected product to the shopping cart.

    ```http
    POST /v1/cart/items HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <access_token>
    Content-Type: application/json

    {
      "productId": "PROD-001",
      "quantity": 1
    }
    ```

    The expected response contains the newly established shopping cart item information.

    ```http
    HTTP/1.1 201 Created
    Content-Type: application/json

    {
      "itemId": "ITEM-001",
      "productId": "PROD-001",
      "quantity": 1,
      "unitPrice": 20.00,
      "subtotal": 20.00,
      "currency": "EUR"
    }
    ```

    The returned `itemId` identifies the newly established cart item. Rather than assuming that a particular identifier will be assigned, the tester obtains the actual identifier from the response and uses it when constructing the subsequent request. In this execution example, the returned identifier is `ITEM-001`.

    At checkpoint 2, the tester submits the following request to modify the quantity of the established cart item.

    ```http
    PATCH /v1/cart/items/ITEM-001 HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <access_token>
    Content-Type: application/json

    {
      "quantity": 3
    }
    ```

    The expected response returns `200 OK` together with the updated item information.

    ```json
    {
      "itemId": "ITEM-001",
      "productId": "PROD-001",
      "quantity": 3,
      "unitPrice": 20.00,
      "subtotal": 60.00,
      "currency": "EUR"
    }
    ```

    At checkpoint 3, the tester retrieves the shopping cart to verify that the accepted quantity and corresponding subtotal are reflected in the observable cart state.

    ```http
    GET /v1/cart HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <access_token>
    ```

    The expected response returns `200 OK` with the following shopping cart information.

    ```json
    {
      "items": [
        {
          "itemId": "ITEM-001",
          "productId": "PROD-001",
          "quantity": 3,
          "unitPrice": 20.00,
          "subtotal": 60.00,
          "currency": "EUR"
        }
      ],
      "subtotal": 60.00,
      "currency": "EUR"
    }
    ```

    At checkpoint 4, the tester requests the checkout review information.

    ```http
    GET /v1/checkout/review HTTP/1.1
    Host: api.test.example.com
    Authorization: Bearer <access_token>
    ```

    The expected response returns `200 OK` and contains the product, quantity, and product subtotal established through the preceding operations, according to the checkout review response contract.

    The following table summarizes the information expected to remain consistent throughout the workflow.

    | Checkpoint | Product identifier | Accepted quantity | Product subtotal |
    | ---------- | ------------------ | ----------------- | ---------------- |
    | 1          | `PROD-001`         | 1                 | €20              |
    | 2          | `PROD-001`         | 3                 | €60              |
    | 3          | `PROD-001`         | 3                 | €60              |
    | 4          | `PROD-001`         | 3                 | €60              |

    If checkpoint 3 returns quantity 3 and subtotal €60 but checkpoint 4 returns quantity 1 and subtotal €20, the checkout review request may have been processed successfully while the workflow's information consistency expectation has failed.

    The tester records the discrepancy at checkpoint 4 without assuming that the underlying cause is associated with a particular application component or data storage mechanism.

    The selected workflow ends with the retrieval of checkout review information, excluding payment and order placement.

The preceding example illustrates how information returned through API operations can establish dependencies between requests. However, workflow correctness also depends on whether operations produce the required changes in application state and whether subsequent operations behave according to those changes. Evaluating these characteristics requires identifying the states relevant to the selected application capability and the operations through which transitions between them may occur.

An **application state** represents the relevant conditions of the application or its resources at a particular point during execution. API operations may retrieve information about an existing state, establish a new state, modify an existing state, or reject an attempted change. Depending on the application requirements, the availability and outcome of an operation may therefore differ according to the state in which it is invoked.

Applying the principles of state transition testing established in [Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md), testers may identify relevant starting states, operations that trigger transitions, expected resulting states, and conditions under which transitions must be prevented. The states selected for evaluation should reflect meaningful application conditions rather than assume that every response or individual data value represents a distinct application state.

!!! example "Evaluating shopping cart state changes through API operations"

    Consider the shopping cart functionality in **Build A**. For the selected evaluation, the tester distinguishes between an empty shopping cart and a shopping cart containing one or more items.

    The applicable requirements establish that available products may be added to the cart, existing items may be modified or removed, and checkout review is only available when the required checkout conditions are satisfied.

    The following table illustrates selected operations and their expected effects on the shopping cart state.

    | Starting state | API operation                | Operation condition       | Expected resulting state | Expected outcome                       |
    | -------------- | ---------------------------- | ------------------------- | ------------------------ | -------------------------------------- |
    | Empty cart     | `POST /cart/items`           | Available product         | Non-empty cart           | Product is added.                      |
    | Empty cart     | `GET /checkout/review`       | Cart contains no items    | Empty cart               | Checkout review is rejected.           |
    | Non-empty cart | `PATCH /cart/items/{itemId}` | Valid quantity            | Non-empty cart           | Quantity and subtotal are updated.     |
    | Non-empty cart | `PATCH /cart/items/{itemId}` | Invalid quantity          | Non-empty cart           | Previously accepted values are retained. |
    | Non-empty cart | `DELETE /cart/items/{itemId}` | Other items remain       | Non-empty cart           | Selected item is removed.              |
    | Non-empty cart | `DELETE /cart/items/{itemId}` | Final item is removed    | Empty cart               | Cart becomes empty.                    |
    | Non-empty cart | `GET /checkout/review`       | Checkout conditions met   | Non-empty cart           | Checkout review information is returned. |

    These states represent a simplified model of the shopping cart behavior relevant to the selected checks. They do not represent every possible state of the online shop.

    The following diagram illustrates the relationship between the selected shopping cart states and the operations that establish, modify, or preserve them.

    ![Shopping cart state changes through API operations](./assets/images/api_shopping_cart_state_changes.png)

    Retrieving checkout review information does not itself establish that the shopping cart has entered a new state. In this illustrative API, the operation retrieves information without modifying the shopping cart.

    Similarly, rejecting an invalid quantity modification must preserve not only the non-empty cart state but also the previously accepted quantity and corresponding subtotal.

    Evaluating state changes therefore requires examining both the resulting state and the relevant information associated with that state.

Although an operation may report a successful state change, the resulting information may not become observable immediately in every application architecture. Some APIs support asynchronous processing or delayed propagation of changes between integrated components. In such situations, the tester must distinguish between an accepted request, a completed operation, and the availability of its results through subsequent operations.

For example, an operation returning `202 Accepted` may require subsequent retrieval of an operation status before the expected resource state can be evaluated. Where delayed updates are supported, the expected completion conditions, permitted delays, and mechanisms for observing completion must be established through the applicable requirements. Repeatedly submitting requests until the expected result appears does not independently establish that the application satisfies those requirements and may conceal timing-related discrepancies.

Workflow evaluation may also involve repeated operations. Depending on the operation semantics and interface contract, repeating a request may preserve an existing state, establish another resource, or produce an additional state change. This distinction is particularly relevant when communication is interrupted and the client cannot determine whether a previously submitted request was processed.

An operation is considered **idempotent** when the intended effect on the server of multiple identical requests is the same as the intended effect of a single such request. This does not require every repeated request to return an identical response. For HTTP-based APIs, GET, PUT, and DELETE have idempotent semantics, while POST and PATCH are not inherently idempotent, although particular operations using these methods may be designed to support idempotent behavior.

!!! example "Evaluating repeated shopping cart operations"

    Consider the shopping cart operations established for **Build A**. Depending on their documented behavior, repeating an operation may produce different functional outcomes.

    | Repeated operation           | Illustrative operation behavior                   | Evaluation focus                                      |
    | ---------------------------- | ------------------------------------------------- | ----------------------------------------------------- |
    | `GET /cart`                  | Retrieves the current cart representation.        | Retrieval does not modify the cart contents.          |
    | `PATCH /cart/items/{itemId}` | Sets the quantity to a specified absolute value.  | Repeating quantity 3 does not increase it to 6.        |
    | `DELETE /cart/items/{itemId}` | Removes the identified cart item.                | Repetition does not remove another item.              |
    | `POST /cart/items`           | Adds a requested product quantity to the cart.    | Repetition follows the documented addition behavior.  |

    Assume that the quantity modification operation sets the selected item quantity to the supplied absolute value rather than increasing it by that value. Submitting `{"quantity": 3}` twice is therefore expected to leave the accepted quantity at 3 and the product subtotal at €60, provided that no other relevant conditions change.

    For the removal operation, the first request may return `204 No Content`, while a subsequent request targeting the removed item may return `404 Not Found`, according to the applicable contract. The different responses do not independently indicate a violation of idempotency because the intended removal effect remains the same.

    The expected behavior of repeated product addition requests must be established separately. Depending on the API design, repeating an addition may increase the existing quantity, create another item, or be prevented from producing a duplicate effect through a supported request identification mechanism.

    These checks evaluate the documented behavior of repeated operations rather than assume that every operation must support safe repetition.

The happy path, state transition checks, and repeated operation checks address selected relationships between API operations. Additional workflows can examine how rejected requests, interruptions, changed access conditions, and changes in resource availability influence subsequent behavior.

!!! example "Evaluating variations of the cart-to-checkout API workflow"

    The following checks extend the cart-to-checkout workflow to other operation sequences and application conditions.

    | Workflow variation        | Sequence of operations or conditions                                      | Evaluation focus                                                    |
    | ------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------- |
    | Alternative path          | Retrieve checkout review, modify the cart, and retrieve checkout review again. | Whether the revised quantity and subtotal are reflected.            |
    | Validation path           | Submit an invalid quantity, submit a valid quantity, and retrieve the cart. | Whether the rejected request preserves state and the valid request updates it. |
    | Interruption and recovery | Update the cart, re-establish authentication after access expires, and retrieve the cart. | Whether the required cart state is retained following re-authentication. |
    | Exception path            | Add a product that subsequently becomes unavailable and request checkout review. | Whether changed product availability is handled as specified.       |

    Each variation requires defined expectations and controlled conditions. For example, evaluating state retention following re-authentication requires an established cart persistence requirement, while evaluating product unavailability requires a controlled change in stock and a specified checkout response.

    The tester should establish these conditions independently of the observed behavior so that the resulting responses and application states can be evaluated against meaningful expectations.

Established API workflows may be suitable for repeated automated execution because request sequences, response expectations, resource identifiers, and state verification steps can be represented in executable test definitions. However, dependent operations require appropriate handling of returned information, failed checkpoints, and starting conditions. Automated execution should not continue a dependent sequence as though its prerequisites had been satisfied when an earlier operation has failed.

Performing these evaluations requires practical mechanisms for constructing requests, managing environment-specific values, obtaining information from responses, and executing related operations. While individual requests may be submitted through general-purpose HTTP clients, dedicated API testing tools provide capabilities that support the organization, inspection, verification, and repeated execution of both independent operations and connected workflows. Understanding these capabilities enables testers to select and configure tools according to the objectives and conditions of their API evaluations.

## API Testing Tools

**API testing tools** provide practical mechanisms for constructing and submitting requests, examining responses, managing execution configurations, and evaluating API behavior against established expectations. Depending on their capabilities, these tools may support individual operation checks, sequences of dependent requests, automated assertions, and repeated execution of organized test collections. Their purpose is to facilitate API testing activities rather than independently determine which operations, conditions, and outcomes require evaluation.

Different tools may be selected according to the testing objectives, interface characteristics, execution approach, and technical requirements of the application. The following table illustrates common categories of tools and their contributions to API testing.

| Tool category              | Purpose within API testing                                              | Illustrative tools     |
| -------------------------- | ----------------------------------------------------------------------- | ---------------------- |
| Interactive API clients    | Construct, submit, organize, and inspect API requests and responses.     | Postman, Insomnia      |
| Command-line HTTP clients  | Submit HTTP requests through command-line instructions or scripts.       | curl, HTTPie           |
| API documentation tools    | Explore documented operations and interact with supported API endpoints. | Swagger UI             |
| API testing frameworks     | Implement executable API checks and assertions within test code.         | REST Assured, Karate   |
| Schema validation tools    | Evaluate exchanged information against defined schemas.                  | Ajv, jsonschema        |
| API simulation tools       | Simulate the behavior of supporting APIs and external dependencies.      | WireMock, MockServer   |
| Performance testing tools  | Evaluate API behavior under specified workload conditions.               | JMeter, k6             |

These categories are not mutually exclusive, since individual tools may provide capabilities associated with several categories. For example, an interactive API client may support manual request execution, automated assertions, schema verification, and collection execution. Tool selection should therefore be based on the capabilities required for the selected evaluations rather than solely on the category to which a tool is commonly associated.

Interactive API clients are particularly useful when constructing requests, exploring exposed operations, and examining returned information during manual and exploratory testing. They typically provide separate areas for configuring request components and inspecting the resulting responses, enabling testers to modify individual request values without reconstructing the entire request.

| Tool capability           | Contribution to API testing                                              |
| ------------------------- | ------------------------------------------------------------------------ |
| Request configuration     | Specify HTTP methods, URLs, parameters, headers, and request bodies.      |
| Authentication settings   | Configure authentication information supported by the selected API.       |
| Response inspection       | Examine returned status codes, headers, bodies, and response timings.     |
| Request history           | Review previously submitted requests and associated responses.            |
| Request organization      | Group related requests according to capabilities or evaluation objectives. |
| Environment configuration | Maintain values associated with different testing environments.           |
| Variable management       | Reuse values across requests and capture information from responses.      |
| Assertions                | Evaluate observed response characteristics against defined expectations. |
| Collection execution      | Execute organized requests and associated assertions.                     |
| Result reporting          | Review execution outcomes and identify unsuccessful checks.               |

As illustrated in the following diagram, an API testing tool provides an interaction point through which testers configure and submit requests and an observation point through which they inspect and evaluate the resulting responses. Additional capabilities, such as variables, assertions, and request collections, support the organization and repeated execution of these evaluations.

![Capabilities of an interactive API testing tool](./assets/images/api_testing_tool_capabilities.png)

Although API testing tools provide different interfaces and configuration mechanisms, the underlying request components remain governed by the applicable API specification. Configuring a request through a graphical interface, a command-line instruction, or executable test code does not change the functional expectations associated with the invoked operation.

!!! example "Constructing and executing an API request using an interactive API client"

    Consider the shopping cart quantity modification operation established for the online shop in **Build A**. The selected cart item is identified as `ITEM-001`, has an initial quantity of 1, and is associated with a product priced at €20.

    Using an interactive API client such as Postman, the tester configures the following request.

    | Configuration area | Configured value                                         |
    | ------------------ | -------------------------------------------------------- |
    | HTTP method        | `PATCH`                                                  |
    | Request URL        | `https://api.test.example.com/v1/cart/items/ITEM-001`      |
    | Authentication     | Bearer token associated with the approved test account.  |
    | Content type       | `application/json`                                       |
    | Request body       | `{"quantity": 3}`                                        |

    After submitting the request, the tester examines the returned response through the response inspection capabilities of the tool.

    | Response characteristic | Expected observation                   |
    | ----------------------- | -------------------------------------- |
    | Status code             | `200 OK`                               |
    | Content type            | `application/json`                     |
    | Item identifier         | `ITEM-001`                             |
    | Product identifier      | `PROD-001`                             |
    | Accepted quantity       | 3                                      |
    | Unit price              | €20                                    |
    | Product subtotal        | €60                                    |
    | Currency                | `EUR`                                  |

    The tester compares the displayed response information with the expectations established by the test basis. The tool facilitates access to this information, but the tester remains responsible for determining whether the observed behavior satisfies the applicable requirements.

    Where the evaluation requires confirmation of the resulting shopping cart state, the tester submits a subsequent `GET /cart` request and examines the returned cart information.

    A successful response indicator displayed by the tool does not independently establish that the functional check has passed.

When constructing requests for repeated execution, some values remain associated with the selected operation, while others depend on the environment, requesting identity, or resources established during testing. Maintaining these values directly within every request may introduce unnecessary duplication and increase the effort required to adapt requests to different execution conditions. **Variables** provide a mechanism for separating reusable or changing values from the request definitions in which they are used.

| Variable category      | Purpose                                                     | Illustrative variable |
| ---------------------- | ----------------------------------------------------------- | --------------------- |
| Environment address    | Identify the API address associated with the environment.    | `baseUrl`             |
| Authentication value   | Supply authentication information for the requesting identity. | `accessToken`       |
| Resource identifier    | Reference a resource established or selected during testing. | `itemId`              |
| Test input             | Supply values selected for a particular check.              | `requestedQuantity`   |
| Expected value         | Represent an independently established expected result.      | `expectedSubtotal`    |
| Execution information  | Retain information required during a sequence of requests.   | `operationId`         |

Variables may be maintained at different scopes depending on the capabilities of the selected tool. Environment-specific variables may apply to requests executed against a particular environment, collection-level variables may be shared across related requests, and execution-specific variables may retain information only for the duration of a particular run. Understanding these scopes is important because incorrectly retained or resolved values may cause requests to target unintended resources or use inappropriate execution conditions.

!!! example "Using environment variables in API request definitions"

    Continuing the shopping cart example, the tester separates environment-specific values and resource identifiers from the quantity modification request.

    The following table illustrates the variables used within the selected testing configuration.

    | Variable             | Established value                         |
    | -------------------- | ----------------------------------------- |
    | `baseUrl`            | `https://api.test.example.com/v1`           |
    | `accessToken`        | Valid token obtained for the test account. |
    | `itemId`             | `ITEM-001`                                |
    | `requestedQuantity`  | 3                                         |
    | `expectedSubtotal`   | 60                                        |

    Using the variable reference syntax supported by Postman, the request URL can be represented as follows.

    ```text
    {{baseUrl}}/cart/items/{{itemId}}
    ```

    The Authorization header can reference the configured access token.

    ```http
    Authorization: Bearer {{accessToken}}
    ```

    The request body can reference the selected quantity.

    ```json
    {
      "quantity": {{requestedQuantity}}
    }
    ```

    Before submission, the tool resolves the variable references using the applicable configuration. Under the established conditions, the resulting request body contains the numerical quantity value.

    ```json
    {
      "quantity": 3
    }
    ```

    The request definition can subsequently be reused with different cart item identifiers or selected quantity values without modifying its underlying structure.

    The variable reference syntax is specific to the selected tool and does not form part of the HTTP or JSON specifications. The tester must ensure that variable substitution produces a valid request with the intended data types.

    Authentication values should be maintained using appropriate secret-handling mechanisms rather than stored directly in shared collections or exported configuration files.

Variables also support the execution of dependent API operations by enabling information obtained from one response to be reused in subsequent requests. This approach, commonly referred to as **request chaining**, is particularly relevant when resource identifiers or other execution-specific values cannot be established before the workflow begins.

!!! example "Capturing a resource identifier for a subsequent API request"

    Consider the cart-to-checkout workflow in **Build A**. The tester first submits the product addition request using the configured environment address.

    ```text
    POST {{baseUrl}}/cart/items
    ```

    The expected response returns `201 Created` together with the newly established cart item information.

    ```json
    {
      "itemId": "ITEM-001",
      "productId": "PROD-001",
      "quantity": 1,
      "unitPrice": 20.00,
      "subtotal": 20.00,
      "currency": "EUR"
    }
    ```

    Using the scripting capabilities of Postman, the tester can evaluate the response and capture the returned cart item identifier through a post-response script.

    ```javascript
    pm.collectionVariables.unset("itemId");

    pm.test("Product addition returns 201 Created", function () {
        pm.response.to.have.status(201);
    });

    if (pm.response.code === 201) {
        const response = pm.response.json();

        pm.test("Response contains a valid cart item identifier", function () {
            pm.expect(response.itemId).to.be.a("string");
            pm.expect(response.itemId.trim()).to.not.equal("");
        });

        if (
            typeof response.itemId === "string" &&
            response.itemId.trim() !== ""
        ) {
            pm.collectionVariables.set("itemId", response.itemId);
        }
    }
    ```

    The captured identifier is subsequently referenced by the quantity modification request.

    ```text
    PATCH {{baseUrl}}/cart/items/{{itemId}}
    ```

    This enables the request to target the resource established during the current workflow execution rather than depend on a predefined identifier.

    Clearing the previously retained identifier helps prevent a failed product addition from leaving an outdated value available for subsequent requests. However, capturing an identifier alone does not establish that all preceding checkpoint expectations have been satisfied.

    Before continuing the workflow, the tester or configured execution mechanism must determine whether the required operation outcome, resource information, and application state have been established. If these conditions are not satisfied, dependent requests should not be executed as though the preceding operation had succeeded.

    The script illustrates response value extraction and variable management. Additional assertions and execution controls are required to implement the complete workflow checks.

While variables enable requests to be constructed using established or dynamically obtained values, **assertions** provide a mechanism for evaluating observed response characteristics against defined expectations. An assertion expresses a condition that must be satisfied for a particular check to pass. API testing tools and frameworks may support assertions concerning HTTP status codes, response headers, returned properties, data types, numerical values, schemas, and other observable characteristics.

| Assertion characteristic | Purpose of evaluation                                      | Online shop example                         |
| ------------------------ | ---------------------------------------------------------- | ------------------------------------------- |
| Status code              | Verify the expected HTTP response status.                  | The response status code is `200`.          |
| Response header          | Verify required response metadata.                         | The media type is `application/json`.       |
| Property presence        | Verify that required information is returned.              | The response contains `itemId`.             |
| Data type                | Verify the representation of a returned value.             | The quantity is represented as a number.    |
| Property value           | Compare a returned value with an established expectation.  | The accepted quantity is 3.                 |
| Numerical calculation    | Compare a calculated result with an expected value.        | The subtotal equals €60.                    |
| Information consistency  | Compare relevant information across responses.             | Checkout retains the accepted quantity.     |
| Schema conformity        | Verify information against the defined schema constraints. | The response satisfies the item schema.     |
| Response timing          | Verify timing against an applicable requirement.           | The response is received within a specified limit. |

Assertions should be derived from the applicable test basis and selected evaluation objectives. Automatically checking every available response property is not necessarily appropriate, since some values may be generated dynamically or may not be relevant to the selected check. Conversely, verifying only the response status code may leave important functional and contractual discrepancies undetected.

!!! example "Defining automated assertions for a quantity modification response"

    Consider the quantity modification request in **Build A**, where the tester requests quantity 3 for a cart item associated with a product priced at €20.

    The expected response status is `200 OK`, and the returned information must reflect the accepted quantity, unchanged unit price, corresponding subtotal, and established resource identifiers.

    The following Postman post-response script illustrates how these expectations may be represented through automated assertions.

    ```javascript
    const response = pm.response.json();

    const expectedItemId = pm.collectionVariables.get("itemId");
    const expectedQuantity = 3;
    const expectedUnitPrice = 20;
    const expectedSubtotal = expectedQuantity * expectedUnitPrice;

    pm.test("Response status is 200 OK", function () {
        pm.response.to.have.status(200);
    });

    pm.test("Response uses the expected media type", function () {
        const contentType = pm.response.headers.get("Content-Type");

        pm.expect(contentType).to.be.a("string");
        pm.expect(
            contentType.split(";")[0].trim().toLowerCase()
        ).to.equal("application/json");
    });

    pm.test("Returned item identifier is correct", function () {
        pm.expect(response.itemId).to.equal(expectedItemId);
    });

    pm.test("Product identifier remains unchanged", function () {
        pm.expect(response.productId).to.equal("PROD-001");
    });

    pm.test("Accepted quantity is correct", function () {
        pm.expect(response.quantity).to.equal(expectedQuantity);
    });

    pm.test("Unit price remains unchanged", function () {
        pm.expect(response.unitPrice).to.equal(expectedUnitPrice);
    });

    pm.test("Product subtotal is correct", function () {
        pm.expect(response.subtotal).to.equal(expectedSubtotal);
    });

    pm.test("Currency remains unchanged", function () {
        pm.expect(response.currency).to.equal("EUR");
    });
    ```

    The expected subtotal is calculated using the independently established unit price and requested quantity rather than values obtained from the response under evaluation.

    Assume that the API returns the following response body with the expected status code and content type.

    ```json
    {
      "itemId": "ITEM-001",
      "productId": "PROD-001",
      "quantity": 3,
      "unitPrice": 20.00,
      "subtotal": 40.00,
      "currency": "EUR"
    }
    ```

    The resulting assertion outcomes are illustrated below.

    | Assertion                          | Expected result    | Observed result    | Outcome |
    | ---------------------------------- | ------------------ | ------------------ | ------- |
    | Response status                    | 200                | 200                | Pass    |
    | Response media type                | `application/json` | `application/json` | Pass    |
    | Item identifier                    | `ITEM-001`         | `ITEM-001`         | Pass    |
    | Product identifier                 | `PROD-001`         | `PROD-001`         | Pass    |
    | Accepted quantity                  | 3                  | 3                  | Pass    |
    | Unit price                         | 20                 | 20                 | Pass    |
    | Product subtotal                   | 60                 | 40                 | Fail    |
    | Currency                           | `EUR`              | `EUR`              | Pass    |

    Although seven assertions pass, the quantity modification check fails because the returned subtotal does not satisfy the applicable functional requirement.

    The individual assertion outcomes help identify which expectations have been satisfied and which discrepancy requires investigation. They do not represent eight independent test cases or establish that seven out of eight application requirements have been satisfied.

    This script assumes that the response body contains valid JSON. A more complete automated test implementation should also handle missing or malformed response bodies so that parsing failures are recorded appropriately.

Assertions may be supplemented by automated schema verification where the applicable API contract provides a machine-readable schema. While individual assertions are useful for evaluating specific functional expectations, schema verification can examine multiple structural characteristics of a response together. As established in [API Contract and Validation Testing](#api-contract-and-validation-testing), these mechanisms serve complementary purposes because structural conformity does not independently establish functional correctness.

When multiple requests and assertions are associated with related application capabilities, API testing tools may support their organization into **request collections**. A collection groups reusable request definitions and may include associated variables, authentication settings, scripts, and assertions. Collections can be organized according to application capabilities, exposed resources, evaluation objectives, or execution sequences.

!!! example "Organizing API checks into request collections"

    Consider the API evaluations established for the online shop. The tester organizes related requests into a collection according to their evaluation objectives.

    | Collection group           | Included requests and checks                               |
    | -------------------------- | ---------------------------------------------------------- |
    | Shopping cart retrieval    | Retrieve cart contents and verify returned information.     |
    | Product addition           | Add products under valid and restricted conditions.         |
    | Quantity modification      | Evaluate accepted quantities and calculated subtotals.      |
    | Request validation         | Evaluate missing, invalid, and incorrectly typed values.    |
    | Product removal            | Remove items and verify the resulting cart state.           |
    | Authentication checks      | Evaluate access using different authentication conditions. |
    | Authorization checks       | Evaluate permitted and restricted resource access.          |
    | Cart-to-checkout workflows | Execute dependent operations and evaluate their consistency. |

    This organization supports the identification and reuse of requests associated with particular evaluation objectives.

    Requests within the quantity modification and validation groups may be designed as independent checks, with the required initial cart state established before each execution. In contrast, requests within the cart-to-checkout workflow group may intentionally depend on resources and information established by preceding operations.

    Organizing requests within the same collection does not independently establish that they can be executed in an arbitrary sequence. Their execution dependencies, starting conditions, and state restoration requirements must be defined separately.

    A request collection is also not necessarily equivalent to a complete test specification. Additional documentation may be required to establish traceability to requirements, test conditions, expected results, and execution limitations.

API testing tools may support **collection execution**, through which multiple request definitions and their associated assertions are executed as an organized sequence. Depending on the selected tool, execution may be initiated interactively, through command-line utilities, or as part of an automated development and delivery process. Such capabilities support repeated evaluations across application builds and environments without requiring testers to submit every request individually.

Collection execution may also support data-driven checks, where the same request definition is executed using different input values and corresponding expectations. This approach is particularly useful for evaluating established equivalence partitions, boundary values, and other recurring input conditions.

!!! example "Executing data-driven quantity modification checks"

    Consider the quantity modification checks established for **Build A** using equivalence partitioning and boundary value analysis. The tester prepares the following execution data in CSV format.

    ```csv
    requestedQuantity,expectedStatus,expectedQuantity,expectedSubtotal
    0,422,1,20
    1,200,1,20
    3,200,3,60
    5,200,5,100
    6,422,1,20
    ```

    Each row represents the input values and expected outcomes associated with an independent check.

    The request definition references the requested quantity, while the associated assertions evaluate the response status and the expected resulting cart state using the values supplied for the current execution.

    The execution sequence for each data row consists of the following activities.

    1. Establish the initial quantity of 1 and subtotal of €20.
    2. Confirm that the required starting conditions have been established.
    3. Submit the quantity modification request using the selected input value.
    4. Evaluate the returned status code and applicable response expectations.
    5. Retrieve the shopping cart and verify the expected quantity and subtotal.
    6. Record the execution outcome.

    The expected quantity and subtotal describe the resulting shopping cart state rather than assume that unsuccessful modification responses contain updated item information.

    The execution mechanism must also interpret the supplied data using the intended data types. For example, numerical values read from an external data file may require explicit conversion before they are used in numerical assertions.

    Repeating the modification request for each data row without restoring the required initial state would not reproduce the independent conditions established by the original test design.

Although interactive API clients provide convenient mechanisms for constructing and organizing requests, other execution approaches may be more appropriate depending on the evaluation objectives. Command-line HTTP clients enable requests to be expressed as executable instructions, while API testing frameworks enable request construction, assertions, setup activities, and execution control to be implemented within test code.

!!! example "Submitting an API request using a command-line HTTP client"

    The shopping cart quantity modification request can also be represented using the command-line HTTP client curl.

    ```bash
    curl -i \
      --request PATCH \
      --url "${BASE_URL}/cart/items/${ITEM_ID}" \
      --header "Authorization: Bearer ${ACCESS_TOKEN}" \
      --header "Content-Type: application/json" \
      --data '{"quantity": 3}'
    ```

    The command assumes that `BASE_URL`, `ITEM_ID`, and `ACCESS_TOKEN` have been established through the applicable execution configuration.

    The `-i` option includes the response headers in the displayed output together with the response body, enabling the tester to inspect the returned status code, headers, and item information.

    Submitting this command exercises the same API operation as the corresponding request configured through an interactive API client. The functional and contractual expectations remain unchanged.

    The command itself does not contain assertions that determine whether the returned quantity, subtotal, or other information satisfies the established requirements. These evaluations must be performed through manual inspection or additional executable verification mechanisms.

The choice between interactive clients, command-line tools, and API testing frameworks depends on the nature of the evaluations and the required execution capabilities. Applying the principles established in [Test Execution](../../test_execution/overview.md), exploratory investigation may benefit from tools that enable requests and input values to be modified interactively, while recurring regression checks may benefit from executable definitions that support controlled preparation, assertions, repeated execution, and integration with development workflows. These approaches can be combined rather than treated as mutually exclusive alternatives.

The information displayed or recorded by an API testing tool also has limitations. For example, response timing measured by a client may include network communication and other client-side overhead rather than represent application processing time alone. Similarly, a successful assertion establishes only that its defined condition has been satisfied, while an unsuccessful assertion may result from an application discrepancy, incorrect test data, an invalid expectation, or a problem within the execution configuration.

Consequently, tool-generated execution outcomes must be interpreted in relation to the established test conditions and evaluation objectives. When an unexpected response or failed assertion is observed, the tester must determine which expectation has not been satisfied, whether the request was executed under valid conditions, and what additional observations may support the investigation. The request information, response contents, execution configuration, assertion outcomes, and relevant application states provide evidence for this activity, forming the basis for investigating and recording API test results.

## Investigating and Recording API Test Results

Investigating API test results involves examining unexpected responses, unsuccessful assertions, and discrepancies in observable application states to determine which expectations have not been satisfied and what conditions may have contributed to the observed behavior. Applying the principles established in [Test Execution](../../test_execution/overview.md) and [Defect Management](../../test_managment/defect_management/defect_management.md), the investigation should establish whether the observed discrepancy concerns application behavior, interface conformity, test data, execution conditions, or the mechanisms used to evaluate the results. Although API responses may provide diagnostic information that supports this investigation, the returned information does not necessarily identify the underlying cause of a discrepancy.

The investigation typically begins by comparing the observed behavior with the applicable expectations and confirming that the request was executed under the required conditions. Depending on the nature of the discrepancy, the tester may examine the submitted request, returned response, resource state, preceding operations, execution configuration, and available diagnostic information. The following table illustrates common investigation activities associated with API test results.

| Investigation activity       | Purpose of investigation                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------- |
| Reviewing expectations       | Confirm that the expected behavior corresponds to the applicable test basis.           |
| Reviewing execution conditions | Confirm the application version, environment, access conditions, and starting state. |
| Inspecting request information | Verify that the submitted method, URL, headers, parameters, and body are appropriate. |
| Inspecting response information | Examine returned status codes, headers, response contents, and error information.   |
| Reviewing resolved variables | Confirm that variable references produced the intended request values.                 |
| Verifying application state  | Determine whether the expected resource state has been established or preserved.       |
| Reviewing preceding operations | Identify whether workflow dependencies and required conditions were satisfied.       |
| Reviewing automated assertions | Determine whether unsuccessful assertions correctly represent the expectations.      |
| Examining diagnostic information | Obtain additional observations from available logs, traces, or operation identifiers. |
| Reproducing the discrepancy  | Determine whether the unexpected behavior occurs again under comparable conditions.    |

The selection of investigation activities depends on the observed discrepancy. An unexpected status code may require examination of the request configuration, access conditions, and applicable operation contract, while an incorrect calculated value may require verification of the supplied input, established test data, and expected calculation. In a dependent workflow, the investigation may begin with the preceding checkpoints to determine whether the conditions required for the affected operation were established.

When examining requests constructed using variables, scripts, or reusable configurations, testers should distinguish between the request definition and the request actually submitted to the API. A request definition may contain the correct variable references while the resolved values identify an unintended resource, use outdated authentication information, or provide an incorrect input value. Similarly, an unsuccessful automated assertion may result from an incorrectly implemented expectation, inappropriate data conversion, or a failure to process the response rather than a discrepancy in the application itself.

!!! example "Investigating an unsuccessful quantity modification assertion"

    Consider the quantity modification operation established for the online shop in **Build A**. The tester submits a request to modify the quantity of cart item `ITEM-001` from 1 to 3. The selected product has an established unit price of €20, and the expected product subtotal is €60.

    The API returns `200 OK` with the following response body.

    ```json
    {
      "itemId": "ITEM-001",
      "productId": "PROD-001",
      "quantity": 3,
      "unitPrice": 20.00,
      "subtotal": 40.00,
      "currency": "EUR"
    }
    ```

    The automated assertion associated with the product subtotal fails because the returned value is 40 instead of the expected value of 60.

    The tester performs the following investigation activities.

    | Investigation activity       | Observation                                                       |
    | ---------------------------- | ----------------------------------------------------------------- |
    | Review applicable requirement | The subtotal must equal the unit price multiplied by the quantity. |
    | Verify initial conditions    | The initial quantity is 1 and the unit price is €20.               |
    | Inspect the submitted request | The request targets `ITEM-001` and contains `{"quantity": 3}`.    |
    | Inspect the response         | The accepted quantity is 3, but the returned subtotal is €40.      |
    | Review the assertion         | The expected subtotal is independently calculated as 3 × €20.     |
    | Verify response conformity   | The returned subtotal satisfies the numerical schema constraints.  |
    | Retrieve the shopping cart   | The subsequent response also contains quantity 3 and subtotal €40. |

    These observations establish that the submitted request and automated assertion correspond to the intended evaluation conditions. The quantity modification response conforms to the relevant structural constraints, but the returned subtotal does not satisfy the functional requirement.

    The subsequent shopping cart retrieval provides additional evidence that the discrepancy is observable beyond the immediate modification response. However, these observations do not independently establish whether the underlying cause concerns calculation logic, stored information, or the construction of the returned representations.

    The tester records the discrepancy as an incorrect product subtotal following quantity modification rather than attribute it to a particular implementation component without supporting evidence.

The preceding example illustrates the distinction between an **observed discrepancy**, a **diagnostic observation**, and a **confirmed cause**. The observed discrepancy establishes how the actual behavior differs from the expected behavior, while diagnostic observations provide additional information that may help explain the discrepancy. Confirming the underlying cause may require access to application logs, execution traces, implementation details, or other information that is not available through the exposed API.

Depending on the application architecture and available access, API responses and supporting diagnostic mechanisms may provide information that assists further investigation.

| Diagnostic information       | Contribution to investigation                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------- |
| HTTP status code             | Identifies the general outcome of HTTP request handling.                              |
| Application error code       | Identifies an application-defined error condition.                                    |
| Error details                | Provides information about rejected input or unsuccessful processing.                  |
| Request identifier           | Helps associate diagnostic information with a particular request.                      |
| Correlation identifier       | Helps associate related processing activities across application components.          |
| Operation identifier         | Enables investigation of processing associated with an identifiable operation.         |
| Response timing              | Provides information about the duration observed by the requesting client.             |
| Application logs             | Provide recorded information about application events and processing activities.       |
| Distributed traces           | Provide information about related processing activities across integrated components.  |

The availability and meaning of this information depend on the application and its diagnostic configuration. For example, a correlation identifier may enable developers to locate related processing activities across multiple services, but the identifier itself does not explain why an operation produced an incorrect result. Similarly, an application error message may describe the condition reported by a component without establishing whether that component is responsible for the underlying discrepancy.

Communication failures require particular attention because the absence of an HTTP response does not necessarily establish that the requested operation was not performed. A request may have failed before reaching the application, processing may have been interrupted, or the operation may have completed without its response reaching the requesting client. Where the operation can modify application state, the tester should examine the relevant resource or operation status before repeating the request. This is especially important when repetition may produce additional effects, as examined in [Testing API Workflows and State Changes](#testing-api-workflows-and-state-changes).

Reproducing a discrepancy may provide additional information about the conditions under which it occurs. However, repeated execution should be performed with awareness of the original starting conditions, operation dependencies, and possible state changes. A successful result obtained during a subsequent execution does not invalidate the original observation, particularly when the discrepancy may depend on timing, resource availability, or other changing conditions. The tester should retain the original evidence and record subsequent executions separately so that differences between their conditions and outcomes can be examined.

Once the observed behavior has been evaluated, the tester records the execution outcome together with the information required to understand and, where possible, reproduce the result. API test records should establish which operation or workflow was evaluated, the conditions under which it was executed, the applicable expectations, the observed behavior, and any relevant supporting evidence. The following table illustrates information that may be included in an API test execution record.

| Record element           | Purpose of recording                                                               |
| ------------------------ | ---------------------------------------------------------------------------------- |
| Test reference           | Identifies the associated test case, checklist item, or evaluation objective.       |
| Execution reference      | Identifies the particular execution of the selected check.                          |
| Application version      | Identifies the evaluated application build or version.                              |
| API version              | Identifies the interface version associated with the execution.                     |
| Test environment         | Identifies the environment and relevant configuration.                              |
| Access conditions        | Identifies the requesting identity, role, or permissions without exposing secrets. |
| Starting conditions      | Describes the resource states and prerequisites established before execution.        |
| Request information      | Records the relevant method, URL, parameters, headers, and request body.            |
| Expected result          | Describes the required response and resulting application behavior.                 |
| Actual result            | Describes the observed response and resulting application behavior.                 |
| Execution outcome        | Records the outcome assigned according to the applicable evaluation criteria.       |
| Workflow checkpoint      | Identifies the affected operation within a dependent sequence, where applicable.    |
| Diagnostic references    | Identifies relevant request, correlation, operation, or log references.             |
| Supporting evidence      | References retained request and response information or other relevant observations. |
| Related defect reference | Links the execution result to an associated defect report, where applicable.        |

The information included in a test record should be appropriate to the evaluation objective and the observed behavior. Recording every available request header, response property, or diagnostic entry is not necessarily required. Instead, the retained information should establish the relevant execution conditions and provide sufficient evidence to support the assigned outcome and any subsequent investigation.

API testing provides several forms of supporting evidence that may be retained when recording results. Unlike UI testing, where screenshots and recordings frequently provide evidence of visible behavior, API testing often produces structured textual information that can be examined directly or processed using supporting tools.

| Evidence type              | Contribution to the test record                                              |
| -------------------------- | ---------------------------------------------------------------------------- |
| Request extract            | Demonstrates the operation and relevant input values submitted to the API.    |
| Response extract           | Demonstrates the returned status code, headers, and relevant response data.   |
| Assertion results          | Identifies the expectations satisfied or violated during automated execution. |
| Schema validation results  | Identifies structural discrepancies within exchanged information.             |
| State verification results | Demonstrates the observable resource state following an operation.            |
| Workflow execution report  | Demonstrates the sequence of operations and associated checkpoint outcomes.   |
| Diagnostic log extract     | Provides additional observations associated with the evaluated operation.     |
| Tool screenshot            | Demonstrates relevant information displayed within an API testing tool.        |

Where possible, request and response information should be retained in a form that preserves the relevant values, data types, and structure. For example, a textual JSON response extract can demonstrate whether a subtotal was returned as a number or a string more directly than a screenshot of a formatted response. Screenshots may nevertheless be useful when the discrepancy concerns the execution configuration, tool behavior, or presentation of assertion results.

Supporting evidence should be captured before subsequent operations modify the relevant resource state or replace execution information retained by the testing tool. Sensitive information, including passwords, access tokens, API keys, session identifiers, and protected personal information, should not be exposed through shared test records or defect reports. Where such information appears within captured requests or responses, appropriate redaction or approved evidence-handling mechanisms should be applied without altering the information necessary to demonstrate the discrepancy.

!!! example "Recording an unsuccessful cart-to-checkout API workflow"

    Consider the cart-to-checkout workflow established for the online shop in **Build A**. The tester starts with an empty shopping cart, an approved customer account eligible for checkout, and an available product identified as `PROD-001` with a unit price of €20.

    During execution, the product is successfully added to the shopping cart, its quantity is modified to 3, and the subsequent cart retrieval confirms the accepted quantity and product subtotal. However, the checkout review operation returns quantity 1 and subtotal €20 instead of retaining the values established through the preceding operations.

    The following table illustrates the recorded workflow checkpoint outcomes.

    | Checkpoint | API operation                | Expected result                 | Actual result                   | Outcome |
    | ---------- | ---------------------------- | ------------------------------- | ------------------------------- | ------- |
    | 1          | `POST /cart/items`           | 201, quantity 1, subtotal €20   | 201, quantity 1, subtotal €20   | Pass    |
    | 2          | `PATCH /cart/items/{itemId}` | 200, quantity 3, subtotal €60   | 200, quantity 3, subtotal €60   | Pass    |
    | 3          | `GET /cart`                  | 200, quantity 3, subtotal €60   | 200, quantity 3, subtotal €60   | Pass    |
    | 4          | `GET /checkout/review`       | 200, quantity 3, subtotal €60   | 200, quantity 1, subtotal €20   | Fail    |

    Although all operations return their expected HTTP status codes, the workflow fails because the checkout review information does not retain the accepted quantity and corresponding product subtotal.

    The following extract from the shopping cart retrieval response demonstrates the information observed at checkpoint 3.

    ```json
    {
      "items": [
        {
          "itemId": "ITEM-001",
          "productId": "PROD-001",
          "quantity": 3,
          "unitPrice": 20.00,
          "subtotal": 60.00,
          "currency": "EUR"
        }
      ],
      "subtotal": 60.00,
      "currency": "EUR"
    }
    ```

    The following extract from the checkout review response demonstrates the inconsistent information observed at checkpoint 4.

    ```json
    {
      "items": [
        {
          "productId": "PROD-001",
          "quantity": 1,
          "unitPrice": 20.00,
          "subtotal": 20.00,
          "currency": "EUR"
        }
      ]
    }
    ```

    The tester records the execution outcome and references the retained request and response evidence.

    | Record element           | Recorded information                                              |
    | ------------------------ | ----------------------------------------------------------------- |
    | Test reference           | `TC-API-WF-01`                                                    |
    | Execution reference      | `RUN-API-01`                                                      |
    | Application version      | Build A.                                                          |
    | API version              | v1.                                                               |
    | Test environment         | Designated API testing environment.                               |
    | Access conditions        | Approved customer account with valid authentication information.  |
    | Starting conditions      | Empty cart, available product, unit price €20, sufficient stock.  |
    | Evaluation objective     | Verify information consistency from product addition to checkout.  |
    | Affected checkpoint      | Checkpoint 4: checkout review retrieval.                           |
    | Expected result          | Checkout review contains quantity 3 and product subtotal €60.      |
    | Actual result            | Checkout review contains quantity 1 and product subtotal €20.      |
    | Execution outcome        | Fail.                                                             |
    | Supporting evidence      | Retained requests and responses for checkpoints 1 to 4.            |
    | Related defect reference | `DEF-API-01`                                                      |

    The investigation confirms that the same authenticated customer and selected product are associated with the preceding operations and the checkout review request. The shopping cart retrieval response establishes that the updated quantity and subtotal were observable before the checkout review operation was invoked.

    The resulting evidence supports reporting a discrepancy in information consistency between shopping cart retrieval and checkout review. It does not independently establish whether the underlying cause concerns checkout processing, information synchronization, stored data, or response construction.

    The associated defect report references the test execution record and retained evidence, establishing traceability between the evaluation objective, observed discrepancy, and subsequent defect management activities.

The recorded outcome should distinguish between a discrepancy observed during valid test execution and a condition that prevents the intended evaluation from being performed. For example, an unavailable authentication service may prevent a quantity modification check from reaching the selected operation, while an incorrect subtotal returned under valid execution conditions represents a discrepancy associated with the evaluated functionality. The assigned outcome should reflect the established evaluation criteria and the extent to which the intended behavior could be examined.

The resulting API test evidence contributes to the evaluation of application behavior, interface conformity, access restrictions, and information consistency from the perspective of programmatic interactions. Its relationship to evidence obtained through other testing perspectives, their respective contributions and limitations, and the considerations involved in selecting and combining them are examined in the [Test Layers Summary](../summary.md).