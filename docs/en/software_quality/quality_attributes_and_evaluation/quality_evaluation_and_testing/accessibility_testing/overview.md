# Overview

**Accessibility testing** evaluates whether software satisfies applicable accessibility requirements and enables people with different access needs to perceive information, understand content, navigate interfaces, and operate available functionality. Whereas functional testing examines whether software performs its intended functions correctly, accessibility testing identifies barriers that restrict access to information and functionality or prevent users from completing intended tasks.

Consider an online shopping application that allows customers to remove products from their shopping carts using a control represented by a graphical icon. Although functional testing may establish that activating the control removes the selected product and updates the shopping cart total correctly, a customer using a screen reader may be unable to determine its purpose if the control does not provide an accessible name. This illustrates how functionality can operate correctly while remaining inaccessible to some users.

Accessibility testing applies to different types of products, technologies, and digital content, with the characteristics of each **accessibility testing target** influencing the applicable requirements, evaluation criteria, and testing approaches.

| Accessibility testing target      | Evaluation focus                                                                                                  |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Web accessibility                 | Web pages, web applications, navigation, content, and interactive interface components.                           |
| Mobile application accessibility  | Mobile application interfaces, touch interactions, gestures, and platform accessibility support.                  |
| Desktop application accessibility | Desktop application controls, navigation, interaction mechanisms, and operating system accessibility support.     |
| Document accessibility            | Electronic documents, including their structure, reading order, text alternatives, and interactive elements.      |
| Multimedia accessibility          | Audio, video, and animations, including captions, transcripts, and audio descriptions.                            |
| Hardware accessibility            | Physical controls, displays, input devices, and other hardware interaction mechanisms.                            |
| Electronic kiosk accessibility    | Self-service terminals, including their software interfaces, physical controls, and information presentation.     |
| Gaming accessibility              | Game interfaces, control mechanisms, audiovisual information, and interactions required during gameplay.          |

These testing targets are not mutually exclusive because a single product may incorporate several technologies and content types. For example, an online shopping application may provide a web interface for browsing products and completing purchases, videos demonstrating product features, and downloadable PDF invoices. Its evaluation therefore encompasses web accessibility testing of the interface and purchasing functionality, multimedia accessibility testing of product demonstrations, and document accessibility testing of invoices.

As discussed in [Software Quality Models and Characteristics Level 1](../../quality_models_and_characteristics/1_level/1_quality_models_and_characteristics.md), **ISO/IEC 25010:2023** addresses accessibility-related properties through inclusivity, a subcharacteristic of interaction capability. Accessibility standards, guidelines, regulatory requirements, and product-specific requirements provide a more detailed basis for establishing accessibility expectations and evaluation criteria according to the characteristics of the product being evaluated.

In [Accessibility Testing Level 1](./1_level/1_accessibility_testing.md), we examine the theoretical foundations that support systematic accessibility evaluation. [Accessibility Testing Level 2](./2_level/2_accessibility_testing.md) extends these foundations through the practical application of accessibility testing techniques, tools, and assistive technologies, while [Accessibility Testing Level 3](./3_level/3_accessibility_testing.md) explores advanced evaluation techniques and the investigation of complex accessibility failures.
