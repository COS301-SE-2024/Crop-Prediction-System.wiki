### Revision History

| Date | Version | Author | Description | Source File |
| --- | --- | --- | --- | --- |
| 16/05/24 | 1.0 | Jacobus Smit | Testing strategy for Crop Prediction System | [Link to Download](https://github.com/COS301-SE-2024/Crop-Prediction-System/files/15337219/Crop.Prediction.System.Testing.Strategy.docx) |

<!-- ## Contents -->

<!-- [Main roles regarding testing](#_Toc166771306)

[Testing Objectives](#_Toc166771307)

[Scope](#_Toc166771308)

[Testing Approach](#_Toc166771309)

[Testing Types](#_Toc166771310)

[Tools](#_Toc166771311)

[Entry and Exit Criteria](#_Toc166771312)

[Risks](#_Toc166771313) -->

# Main roles regarding testing

- Primary test engineer
  - Jacobus Smit
- Secondary test engineer
  - Saeed Mangera

Testing Objectives:

- Ensure all core functionalities work flawlessly.
- Ensure all the subsystems in the application work flawlessly alone as well as in unison.
- Ensure no broken code is submitted.
- Deliver a user-friendly and intuitive interface for a smooth user experience

Scope:

The testing will be subdivided into three categories:

1. Unit testing
    1. Testing individual elements and functions within the system
2. Integration testing
    1. Testing if the individual systems perform as expected when integrated with the entire system
3. End-To-End testing
    1. Testing if the entire systems performs to a set degree of accuracy and if all the subsystems can work in unison

# Testing Approach

A combination of manual testing as well as automated testing will be implemented:

- Manual testing will focus on user experience and usability testing, this will also include End-To-End testing when user experience is a major focus.
- Automated testing will conduct the unit testing, integration testing as well as End-To-End testing.

# Testing Types

- Functional Testing:
  - Validate the core functionalities of the system.
- Performance Testing:
  - Test loading speeds, responsiveness, and stability.
- Security Testing:
  - Identify vulnerabilities related to user data, such as no other farmer should be able to see your own personal data.
- Usability Testing:
  - Test how easy it is to interact with the application and the overall user experience

# Tools

- Jest:
  - Jest will be used to run the unit tests as well as the integration testing. This will include tests like entering data into the system for evaluation, returning specific variables from the AI model or from the database
- Cypress:
  - Cypress will be used for End-to-End testing as it can run tests in a real browser, allowing us to simulate user interactions and verify how the entire application behaves
- PyTest:
  - PyTest will be used to add testing to all unit tests, integration tests, and end-to-end tests as well as functionality tests since majority of our code will be written in python.

# Entry and Exit Criteria

- Entry Criteria:
  - Unit Testing:
    - Function or unit being tested must be completely developed and documented to ensure no units under construction is being tested.
  - Integration Testing:
    - All the individual units being tested must have passed the unit testing phase and must be working as expected.
  - End-to-End Testing:
    - The all subsystems and units must have passed before testing End-to-End else faulty integrations or units could cause issues that stem from those exact reasons
- Exit Criteria:
  - All defects within each of the testing areas are fixed and re-tested.
  - Usability testing shows a positive user experience.

# Risks

Product doesn’t meet user needs or standards:

- **Description:** The quality of the product is not up to standard or is difficult to use.
- **Mitigation:**
  - Incorporate user research through the development process to understand user needs.
  - Conduct usability testing with users to get feedback on the product.

Technical Issues and Bugs:

- **Description:** The product has bugs, crashes, or performance issues that hinder user experience.
- **Mitigation:**
  - **Unit Testing**: Write unit tests to verify individual functionalities work as intended.
  - **Integration Testing:** Test how different parts of the product work together seamlessly.
  - **Re-Test code:** After making changes to code to fix issues and bugs, re-run the tests to ensure that no other parts of the system has been affected by the new changes.

Scope Creep:

- **Description:** Product features and functionalities keep expanding beyond initial scope leading to long delays and potential feature bloat.
- **Mitigation:**
  - **Clear Requirements:** Define clear and well-documented product requirements at the start of the project.
  - **Approve Changes:** Evaluate and approve any proposed scope changes.