# Overview

Software applications can consist of multiple architectural elements that work together to provide functionality and manage information. Depending on the architecture of an application, its behavior can be examined through different points of interaction and observation, including the **user interface (UI)**, **application programming interface (API)**, and **database (DB)**. Although these are commonly associated with different application layers, their organization and accessibility depend on the architecture of the system under test.

The **user interface (UI)** enables users to interact with the application and observe its responses, while an **application programming interface (API)** provides a defined means through which software components or systems can communicate and access application functionality. The **database (DB)** supports the storage, retrieval, and management of application data. Together with the application logic responsible for processing operations and applying business rules, these architectural elements can contribute to the execution of application functionality.

As illustrated in the following diagram, these elements may interact when an application processes a user request. When a customer adds a product to a shopping cart, for example, the user interface may initiate an API request through which the corresponding application logic processes the operation and retrieves or updates stored data. The resulting information may then be returned through the API and presented to the customer through the user interface. This interaction represents a common architectural arrangement rather than a structure followed by every software application.

![Application Layers](./assets/images/application_layers.png)

From a testing perspective, these architectural elements provide different means of interacting with the application and observing its behavior. **UI testing** examines application behavior and presentation through the user interface, **API testing** evaluates application operations through exposed programmatic interfaces, and **database testing** examines stored data and database-related behavior. As illustrated in the following diagram, each testing perspective provides access to different aspects of the application and the information available for their evaluation.

![Testing Perspectives Across Layers](./assets/images/test_layer_perspectives.png)

The following topics examine these testing perspectives individually, establishing the characteristics and practical considerations associated with testing through the [User Interface (UI)](./test_layer_ui/test_layer_ui.md), [Application Programming Interface (API)](./test_layer_api/test_layer_api.md), and [Database (DB)](./test_layer_db/test_layer_db.md). Since these perspectives are not dependent on a prescribed testing sequence, the topics may be explored independently.
