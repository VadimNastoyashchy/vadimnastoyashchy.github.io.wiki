

**Test Plan**

Project Name: VAD-NAST

Date: 29.01.2025

Prepared by: QA Team

Version: 1.0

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

**Description for each item and examples of descriptions**

 **1\. Test Plan Identifier**  
TP-\[Unique Number\]: Test plan for [VAD-NAST](https://vadimnastoyashchy.github.io/) project

 **2\. Introduction**  
This test plan outlines the testing strategy and detailed approach for validating the VAD-NAST project's functionality, performance, and reliability. This testing initiative aims to ensure that the specified website meets its design specifications and requirements, thereby ensuring a high-quality experience for end-users.  
	  
   
**3\. Test Items**  
This test plan covers the following components/features of the VAD-NAST project:

* Feature A: Home page  
* Feature B: Article page  
* Feature C: About page   
* Feature D: Header component  
* Feature E: Sidemenu component  
* Feature F: Commet component   
* Feature J: Footer component

 **4\. Features to be Tested**  
The following features are included in this test cycle:

1. Detailed description of **Feature A**: Home page  
* Testing will cover the responsiveness of the page on various devices  
* Verification of all hyperlinks to ensure they lead to the correct pages  
* Check the loading speed of the page to ensure it meets performance benchmarks  
* Checking if tags are working correctly  
2. Detailed description of **Feature B**: Article page  
* Testing will cover the responsiveness of the page on various devices and the correct loading of images  
* Verification of all hyperlinks to ensure they lead to the correct pages  
* Review of the text formatting and visual layout to ensure consistency across different articles  
3. Detailed description of **Feature C**: About page  
* Testing will cover the responsiveness of the page on various devices and the correct loading of images  
* Verification of all hyperlinks to ensure they lead to the correct pages  
4. Detailed description of **Feature D**: Header component  
* Testing will focus on the functionality and visibility of the header across screen sizes  
* Verification of navigation links in the header to ensure they point to the intended sections of the website.  
* Check the ability of opening the sidemenu component  
* Verification of correct working the search field  
5. Detailed description of **Feature E**: Sidemenu component  
* Verification of all hyperlinks to ensure they lead to the correct pages  
* Verification of all icons to ensure they represent the correct platform  
* Subscribe ?  
6. Detailed description of **Feature F**: Commet component   
* Testing the responsiveness of the comments section to ensure it is accessible and functional on various devices  
* Check the 'Sign in with GitHub' button for its correct functionality  
* Check the ‘Sign out’ button for its correct functionality  
* Check the functionality of adding comments  
* Verify the user’s info like nickname and time he left the comment  
* Check the ability to put and remove reactions  
* Verification of input field like comment input and its preview  
7. Detailed description of **Feature J**: Footer Component  
* Ensure that the Footer component is consistently visible and functions correctly on all pages of the website when viewed   
* Verification of all links within the Footer to ensure they lead to the correct pages or external resources. This includes social media links, privacy policy, terms of service, and other important navigational or legal links.  
* Verification of all icons to ensure they represent the correct platform

 **5\. Approach**  
The testing will be conducted in accordance with the following strategies and methodologies:

* **Functional Testing**: To verify that each function of the software operates in conformance with the requirement specification.   
* **Performance Testing**: To ensure the application responds quickly and remains stable under typical and peak load conditions.  
* **Usability Testing**: To confirm that the application is intuitive and easy to use from an end-user perspective.  
* **Responsive Testing**: To consider the variety of devices used to access the website, responsive testing will be conducted to ensure that all pages render correctly across different screen sizes and orientations.  
* **Regression Testing**: Whenever changes are made to one part of the website, regression tests will be conducted to ensure that these updates have not adversely affected any existing functionalities.  
* **Integration Testing**: To ensure that different components of the website work well together as a whole.  
* **System Testing**: To evaluate the system’s compliance with the specified requirements as a complete and integrated system.  
* **Accessibility Testing**: To ensure that the website is accessible to all users, including  to people with disabilities such as visual, hearing, mobility, and cognitive impairment.   
* **User Acceptance Testing**: To confirm that the website meets the needs and expectations of its intended users.

 **6\. Item Pass/Fail Criteria**  
For a test case to pass, all the expected outcomes must align with the specified requirements. Any deviation from this will be considered as a failure, and the issue will be documented for further analysis and resolution. 

| Feature | Passed Criteria | Failed Criteria |
| ----- | ----- | ----- |
| **Feature A**: Home Page | The home page loads correctly within acceptable loading times across all devices | The page takes too long to load |
|  | All hyperlinks direct to correct pages, and the page adjusts appropriately for different screen sizes | The hyperlinks are broken or direct to the wrong pages, or responsiveness issues are observed across different devices |
|  | All tags correctly display the appropriate group of articles associated with the hashtags | Tags don’t lead to the appropriate group of articles |
| **Feature B**: Article Page | Articles display correctly with all media elements like images loading without error | Problems in loading media elements  |
|  | All hyperlinks direct to correct pages, and the page adjusts appropriately for different screen sizes | The hyperlinks are broken or direct to the wrong pages, or responsiveness issues are observed across different devices |
| **Feature C**: About Page | The page is fully responsive, loads correctly | The page takes too long to load and unresponsive on any tested device |
|  | All hyperlinks direct to the intended destinations and image loading without error | The hyperlinks are broken or direct to the wrong pages, problems in loading media elements  |
| **Feature D**: Header Component | Navigation links in the header work correctly | The hyperlinks are broken or direct to the wrong pages |
|  | The header is visible on all pages and is responsive to different screen sizes | Header fails to display or respond correctly |
|  | The search field and sidemenu function correctly | Sidemenu and search do not work |
| **Feature E**: Sidemenu component | All links and icons in the sidemenu direct correctly and represent the intended platform. | The hyperlinks are broken or direct to the wrong pages, icons are broken |
|  | The sidemenu is functional across all devices | Display issues on any device or screen size |
| **Feature F**: Comments Component | Comments can be added and replied to without issue | Failure in comment operations |
|  | Sign-in and sign-out functionalities are seamless and function as expected across all devices | Sign-in/out difficulties, or responsiveness issues |
| **Feature J**: Footer Component | All footer links and icons direct correctly and are consistent across all pages | The hyperlinks are broken or direct to the wrong pages, icons are broken |
|  | The footer is visible and functional on all devices | Display issues on any device or screen size |

 **7\. Test Deliverables**

* Test Plan Document – provides a detailed outline of the testing strategy, approach, resources, schedule, and criteria related to the QA activities for the project  
* Test Cases – include expected results and criteria for each test case to help determine the pass or fail status of the system functionalities  
* Test Scripts – scripted sequences that are used during automated testing. These scripts are written to perform tests systematically and repeatably on the software application to ensure consistent test execution  
* Test Reports – detailed reports prepared after each testing cycle, summarizing the testing outcomes, coverage, and the status of the testing phase  
* Defect Reports – reports that meticulously document any defects found during the testing process


 **8\. Testing Tasks**

1. Preparing test environments  
* **Responsibility**: Tester  
* **Description**: Set up and configure the testing environments to mimic the production and development environments. This includes provisioning of hardware, installation of software, and configuration of network settings.  
2. Creating and reviewing test cases  
* **Responsibility**: Tester  
* **Description**: Develop detailed test cases based on the requirements and specifications outlined in the test plan. Each test case must be peer-reviewed to ensure thoroughness and accuracy.  
3. Executing test cases  
* **Responsibility**: Tester  
* **Description**: Conduct the testing according to the prepared test cases. This includes functional, performance, usability, and security testing.   
4. Reporting on bugs and issues  
* **Responsibility**: Tester  
* **Description**: Document all bugs and issues discovered during the test execution using the designated bug tracking tool. Include detailed information such as steps to reproduce, expected vs. actual outcomes, screenshots, and severity of the bug.  
5. Analyzing test results and providing feedback  
* **Responsibility**: Testing Team Lead  
* **Description**: Analyze the compiled test results to assess the quality of the application. Provide feedback and recommendations to the development team for improvements. Prepare test report summaries for stakeholder review.

 **9\. Environmental Needs**

1. Hardware Requirements:  
* Computers: Workstations with minimum specifications of an Intel i5 processor or M1, 8GB RAM, and 256GB SSD  
* Mobile Devices: Latest or previous versions of smartphones to test responsiveness and compatibility  
2. Software Requirements:   
* Operating Systems: minimum Windows 10/macOS Mojave; minimum iOS 14/Android 11  
* Browsers: Google Chrome (latest version)  
* Test Automation Tools: Playwright  
* Bug Tracking Tools: Jira  
3. Additional Tools and Software:  
* Source Code Management: Git  
* Continuous Integration/Continuous Deployment (CI/CD) Tools: GitHub Actions  
* GitHub link repository: [https://github.com/VadimNastoyashchy/vadimnastoyashchy.github.io](https://github.com/VadimNastoyashchy/vadimnastoyashchy.github.io) 


  
 **10\. Responsibilities**

1. Product Owner \[Vadym Nastoiashchyi\]  
* Clarifying the product vision and detailed user requirements.  
* Providing quick decisions on issues and changes emerging from test results that may impact the product scope or timeline.  
* Reviewing test plans and cases to ensure they adequately cover the intended use cases and user stories.  
*  Participating in key testing reviews and approving the scenarios for User Acceptance Testing (UAT).  
*  Assessing the overall quality of the product post-testing and before release to make the final go/no-go decision.  
2. Testing Team Lead \[Oleh Babenko\]  
* Overall management and coordination of testing activities.  
* Development and approval of test strategies and plans.  
* Designing and overseeing the creation of detailed test cases to align with project requirements.  
* Organizing and coordinating User Acceptance Testing (UAT) with selected end users to collect actionable feedback.  
3. General Tester \[Maryna Mala\]  
* Executing test cases, including functional, performance, and security tests.  
* Detailed documentation of test outcomes, issues encountered, and insightful analysis on the results.  
* Setting up and maintaining test environments tailored for specific test cases.  
* Assisting in the automation of test processes and execution of automated tests.  
* Supporting performance testing activities by configuring tests, analyzing results, and recommending optimizations.  
* Cooperating closely with the Testing Team Lead to ensure efficient communication and comprehensive reporting to stakeholders.




**11\. Schedule**

| Week | Activity Description | Key Deliverables |
| ----- | :---- | :---- |
| 1 | Test planning and preparation | Test Plan Document finalized Setup of Test Environment |
| 2 | Test Case Creation and Test Execution | Creation and Review of Test Cases Execution of Initial Test Cases |
| 3 | Test Execution and Initial Result Review | Completion of Remaining Test Cases Detailed Bug and Defect Reporting |
| 4 | Results Analysis, Final Review, and Closure | Comprehensive Analysis of All Test Results Final Test Report Project Retrospective and Closure Activities |

 **12\. Approval Criteria**

1. **Test Plan Approval**. Before any testing activities commence, the complete test plan must be reviewed and approved by: Product Owner \[Vadym Nastoiashchyi\], Testing Team Lead \[Oleh Babenko\]  
2. **Sprint Review Approvals**. After each sprint (week), where specific testing tasks are completed, a brief review and approval are required from: Product Owner \[Vadym Nastoiashchyi\], Testing Team Lead \[Oleh Babenko\]  
3. **Final Testing Report and Project Closure Approval**. Testing Team Lead \[Oleh Babenko\] and Product Owner \[Vadym Nastoiashchyi\] must approve the final testing report and any post-testing documentation. This confirms that all testing objectives have been achieved and the product meets the required standards.

 **13\. Tools**

1. Test Management and defect Tracking: JIRA  
2. Test Automation Tools: Playwright  
3. Source Code Management: Git  
4. Continuous Integration/Continuous Deployment (CI/CD) Tools: GitHub Actions

