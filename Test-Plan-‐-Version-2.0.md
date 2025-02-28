

**Test Plan**

Project Name: VAD-NAST

Date:28.02.25 

Prepared by: QA Team

Version: 2.0

**Table of Contents**

| Test Plan Identifier |
| :---- |
| Introduction |
| Test Items |
| Features to be Tested |
| Approach |
| Item Pass/Fail Criteria |
| Test Deliverables |
| Testing Tasks |
| Environmental Needs |
| Responsibilities |
| Schedule |
| Approval Criteria |
| Tools |
| Links |

**Description for each item and examples of descriptions**

 1\. Test Plan Identifier  
TP-001: Test plan for VAD-NAST

 2\. Introduction  
This test plan outlines the testing strategy and detailed approach for validating the functionality, performance, and reliability of Personal blog. The purpose of this testing initiative is to ensure that the Personal blog meets its design specifications and requirements, thereby ensuring a high-quality experience for end-users.

 3\. Test Items  
This test plan covers the following components/features of the Personal blog:  
\- Search bar   
\- Tag archive  
\- Side navigation bar  
\- Footer  
\- Comments section  
\- Article page  
\- Email subscribe section

 4\. Features to be Tested  
The following features are included in this test cycle:  
\- The search bar allows users to quickly find content within the blog by entering keywords or phrases. It should support real-time suggestions, autocomplete functionality, and display relevant results efficiently. Edge cases such as typos, synonyms, and special characters should be tested.  
\- The tag archive provides categorized access to blog posts based on assigned tags. Users should be able to click on a tag and view all related posts. Testing should include tag filtering, pagination, and verifying the accuracy of displayed posts.  
\- The side navigation panel is used by users to navigate through the following pages of the site:  
Home \- the main page of the site.  
About \- a page with information about the site and the owner.  
Newsletter \- a page for subscribing to a monthly mailing list with useful information and articles.  
Privacy policy \- as well as a page with a privacy policy.

\- The footer contains essential links such as GitHub and LinkedIn. Testing should verify the correctness of all links, responsive design, and accessibility compliance.

\- The comments section allows users to leave feedback on articles. It should support adding, editing, and deleting comments while ensuring proper moderation and spam prevention. 

\- The article page displays blog posts with relevant metadata such as date, time to read and related articles. Testing should ensure correct content rendering, navigation to related articles, and social sharing functionality.

\-The email subscription section enables users to sign up for newsletters. It should validate email formats, prevent duplicate subscriptions, and send confirmation emails. Testing should cover different email providers and edge cases such as invalid inputs.

 5\. Approach  
The testing will be conducted in accordance with the following strategies and methodologies:  
\- Functional Testing: To verify that each function of the software operates in conformance with the requirement specification.  
\- Performance Testing: To ensure the application responds quickly and remains stable under typical and peak load conditions.  
\- Usability Testing: To confirm that the application is intuitive and easy to use from an end-user perspective.  
\- GUI Testing: To check the interface for compliance with requirements, such as size, font, colors.  
\- Integration Testing: To verify the interactions between different modules of the application.  
\- Regression Testing: To ensure that new changes do not negatively impact existing functionality.  
\- System Testing: To evaluate the complete application as a whole and validate that it meets the specified requirements.  
\- Accessibility Testing: To ensure that the application complies with accessibility standards and is usable by people with disabilities.  
\- User Assumptions Testing: To verify assumptions made about user behavior, such as expected workflows, common actions, and usability expectations.

 6\. Item Pass/Fail Criteria  
For a test case to pass, all the expected outcomes must align with the specified requirements. Any deviation from this will be considered as a failure, and the issue will be documented for further analysis and resolution.

 7\. Test Deliverables  
\- Test Plan Document.  
\- Test Cases.  
\- Test Scripts.  
\- Test Reports.  
\- Defect Reports.

 8\. Testing Tasks  
\- Preparing test environments.  
\- Creating and reviewing test cases.  
\- Executing test cases.  
\- Reporting on bugs and issues.  
\- Analyzing test results and providing feedback.

9\. Environmental Needs

Hardware Requirements:

1) CPU: Intel i5 (10th Gen) or AMD Ryzen 5 equivalent   
   1. Chosen for its balance between performance and affordability, ensuring smooth test execution.  
2) RAM: 8GB minimum (16GB recommended)   
   1. 8GB is the minimum for handling test environments, while 16GB ensures smoother multitasking, especially for parallel execution.  
3) Storage: 256GB SSD (recommended for faster performance)   
   1. SSD improves read/write speeds, reducing build times and test execution delays.  
4) GPU: Integrated graphics or dedicated GPU for performance testing   
   1. Required for UI performance testing, rendering heavy pages, and handling animations smoothly.

Software Requirements:

1) Operating Systems:   
   1. Windows 10 (most widely used Windows OS) – Still dominates the market, ensuring compatibility with enterprise environments.  
   2. macOS Catalina (83.36% among all versions of macOS) .  
   3. Ubuntu 20.04 LTS (popular long-term support version) – Preferred for Linux-based environments with long-term updates and security patches.

2) Web Browsers: Chrome (latest version)   
   1. Chrome is widely used, supports automation testing well, and aligns with real-world user statistics.  
3) Mobile Devices: iPhone 13 (iOS 17\) and Google Pixel 7 (Android 14\)   
   1. iPhone 13 represents a popular iOS device with stable performance and updates.  
   2. Pixel 7 is a reference Android device, ensuring compatibility with the latest Android features.  
4) Application Server: Node.js (latest LTS version)   
   1. Chosen for stability and long-term support, ensuring compatibility with the backend services.  
5) Test Frameworks: Playwright

 10\. Responsibilities  
\- Product Owner (Vadim Nastoiashchyi): Provides requirements, checks the team's work, reviews the test plan and test cases, and influences all processes related to product development, including feature additions.  
\- QA Lead (Oleh Babenko): In charge of testing activity, creating and accepting the test plan and test strategy, developing test cases, communicating with the Product Owner, and managing testing processes.  
\- Tester (Yaroslav Kravchenko): Responsible for setting up the environment, writing and executing tests, maintaining test automation scripts, and supporting overall test execution.

 11\. Schedule

| Phase | Start Date | End Date | Description |
| :---- | :---- | :---- | :---- |
| Test planning | 27.02.25 | 28.02.25 | Define scope, objectives, test approach, and finalize test plan. |
| Test Case Preparation | 28.02.25 | 02.03.25 | Design, review, and finalize test cases. Prepare test data and environment. |
| Test Execution | 02.03.25 | 03.03.25 | Execute test cases, report bugs, and perform exploratory testing. |
| Results Review & Bug Fixing | 04.03.25 | 05.03.25 |  Analyze test results, prioritize defect resolution, and conduct re-testing.  |
| Test Closure | 06.03.25 | 06.03.25 | Document final reports, summarize findings, and provide recommendations. |

 12\. Approval Criteria  
The test plan, including all phases of testing, requires approval by:  
\- Project Manager: Vadym Nastoiashchyi  
\- QA Lead: Oleh Babenko

 13\. Tools  
\- Test Management: JIRA  
\- Defect Tracking: JIRA  
\- Performance Testing: JMeter  
\- Automation tools: Playwright  
\- CI/CD Integration: GitHub Actions

14.Links  
\- [GitHub](https://github.com/VadimNastoyashchy/vadimnastoyashchy.github.io)  
\- [JIRA](https://vadnast.atlassian.net/jira/software/projects/VADNAST/boards/1/backlog)  
\- [Site](https://vadimnastoyashchy.github.io)  
\- [GitHub Actions](https://github.com/VadimNastoyashchy/vadimnastoyashchy.github.io/actions)  
