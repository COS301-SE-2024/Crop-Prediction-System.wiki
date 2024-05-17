
This document outlines the Git standards we'll follow for version control and collaboration on our AI Crop Prediction PWA project. Using these practices will ensure a smoother workflow, improved code maintainability, and effective teamwork.

### 1. Introduction

Effective use of Git is essential for managing code versions, tracking changes, and collaborating efficiently. Following these consistent Git practices will streamline our development process and promote code quality.

### 2. Branching Strategy

We'll adopt a simplified version of the Gitflow branching strategy for our project. 
This workflow involves:

- **Master branch:** Represents the stable and deployed version of the application.
- **Develop branch:** Serves as the base for ongoing development. New features branches are branched off from develop.
- **Feature branches:** Created for developing new features or functionalities. These branches are branched off from develop and merged back after completion and review.
    
For this workflow we decided to only use the branches named in above to simplify our development process. We therefore chose to exclude the use of both the hotfix and the release branch. 
We did this for the following reasons:
- **Reduced complexity:** For smaller projects or teams with a rapid development cycle, managing hotfix and release branches can add unnecessary complexity.
- **Streamlined workflow:** Eliminating the release branch simplifies the branching process, especially if deployments are frequent or automated.

**Branch Naming Conventions:**

Use descriptive and clear names for branches that reflect their purpose.
Feature branches should start with **'feature/'**, and then the name of the branch.
Examples:

- feature/testing
- feature/login-functionality
- feature/data-integration

### 3. Commit Message Guidelines

Clear and informative commit messages are crucial for understanding code changes and project history. We'll follow a consistent format for commit messages:

**Subject line (50 characters or less):**  A concise description of the change, written in the imperative tense and present voice (e.g., "Fix login form validation").

**Example:** 

![image](https://github.com/COS301-SE-2024/Crop-Prediction-System/assets/97939187/08c66e88-1e2d-4e3f-bb80-5e17878db59c)


### 4. Pull Request Guidelines

Pull requests are essential for code review and collaboration. Here's how we'll handle them:

**Creating a Pull Request to the DEVELOP branch:**
1. Create a feature branch from the develop branch.
2. Fix the bug or implement your feature.
3. Write clear and concise commit messages for your changes.
4. Push your changes to the remote repository.
5. Create a pull request from your branch to the develop branch.
6. Provide a descriptive title and clear message explaining the changes in the pull request.
7. Link any related issues or tickets to the pull request.
8. Request at least one (1) team member to review your pull request.
9. Address any feedback or suggestions during the code review process.
10. Ensure all relevant tests pass before merging (automated or manual).
11. Once approved, merge the pull request into the develop branch.
12. Close the pull request.

**Creating a Pull Request to the MAIN branch:**
1. Make sure the develop branch is stable and up to date.
2. Create a pull request from the develop branch to the main branch.
3. Provide a descriptive title and clear message explaining the changes in the pull request.
4. Link any related issues or tickets to the pull request.
5. Request at least two (2) team member to review your pull request.
6. Address any feedback or suggestions during the code review process.
7. Ensure all relevant tests pass before merging (automated or manual).
8. Once approved, merge the pull request into the develop branch.
9. Close the pull request.

**Code Review:**
- Team members are expected to review assigned pull requests promptly.
- Provide constructive feedback, suggest improvements, and ask clarifying questions.
- Approve pull requests once the changes are satisfactory.

**Addressing Feedback:**
- The contributor should address any feedback or issues raised during the review.
- Push additional commits to the branch if necessary.

**Merging Pull Requests:**
- Once approved and all relevant tests pass, then the pull request can be merged into the target branch.

### 5. Conflict Resolution

Merge conflicts can occasionally arise when working with Git. Here's how we'll approach them:
- Use visual merge tools or command-line tools to identify and resolve conflicts effectively.
- Communicate clearly with other developers if conflicts occur to find solutions collaboratively.