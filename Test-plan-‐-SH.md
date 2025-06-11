# Test Plan
**Project name**: Vadym Nastoiashchyi Personal Blog  
**Project ID**: VNPB  
**Created by**: Serhii Honcharuk  
**Version**: 1.0  

# Table of contents
1. [Introduction](#1-introduction)
2. [Scope of testing](#2-scope-of-testing)
3. [Quality and acceptance criteria](#3-quality-and-acceptance-criteria)
4. [Critical success factors](#4-critical-success-factors)
5. [Resources](#5-resources)  
  5.1. [Test team](#51-test-team)  
  5.2. [Test tools](#52-test-tools)  
  5.3. [Test environment](#53-test-environment)  
6. [Test documentation and deliverables](#6-test-documentation-and-deliverables)

# 1. Introduction
This document outlines the approach and methodologies the testing team will use to plan, organize, and execute testing for the Vadym Nastoiashchyi Personal Blog project. The objective of this plan is to define the testing strategy, scope, resources, schedule, and deliverables required to ensure the system under test meets the expected quality standards.

The purpose of testing is to verify that all functional and non-functional requirements are correctly implemented and that the system performs as intended.

# 2. Scope of testing
**Components/features to be tested:**
- Home page (Blog feed);
- Header;
- Footer;
- Newsletter;
- Search;
- Blog post page;
- Side navigation menu;
- About page;

**Components/features not to be tested:**
- Privacy policy page
- Contact via email

# 3. Quality and acceptance criteria
## Acceptance criteria
**Home page (Blog feed)**:
- Displays a list of posts sorted by date (newest first).
- Each post preview includes title, preview image, date of publication, and estimated time to read.
- Clicking a post preview navigates to the full post page  

**Header**:
- Visible and consistent on all pages
- Includes logo, menu button, and search icon

**Footer**:
- Visible and consistent on all pages  
- Displays copyright notice and social media icons

**Newsletter**
- Users can submit an email address to subscribe

**Search**
- Users can search blog posts by keyword
- Search results display only posts that contain the entered keyword

**Blog post page**
- Displays the full content of a post
- Users have an option to subscribe to the newsletter
- Includes a comments section, where users authenticated via their GitHub accounts can comment on the post
- Has links to similar useful posts

**Side navigation menu**
- Slides in from the left side of the screen when triggered, both on desktop and mobile
- Contains links and buttons that represent different sections of the website
- Clicking links/buttons navigates the users to the corresponding pages

**About page**
- Displays the blog author's photo, biography, and contact information

## Quality criteria
- Design is consistent across all pages (fonts, color scheme, spacing)
- UI is intuitive with clear labels
- Pages load within 2 seconds under normal conditions
- Elements are responsive and adapt to desktop and mobile screens without overlapping
- All text is readable with sufficient contrast
- All features work correctly on major browsers (Chrome, Firefox, Safari)
- No broken links, images, or unresponsive buttons

# 4. Critical success factors
- Adhere to the schedule, complete all testing on time
- No critical or major-severity bugs left unresolved

# 5. Resources
## 5.1. Test team
| Project role      | Name                | Resposibility |  
| ----------------- | ------------------- | ------------- |  
| Product owner     | Vadym Nastoiashchyi | <ul><li>Prioritize features and requirements</li><li>Consult on feature behavior, and expected outcomes</li><li>Review and approve test plan and test results</li><li>Assess overall product quality</li><li>Participate in defect triage and prioritization</li><li>Review acceptance test results and provide formal approval based on predefined acceptance criteria</li><li>Make go/no-go decisions for release</li></ul> |  
| Test lead, Tester | Serhii Honcharuk    | <ul><li>Develop and maintain the test plan</li><li>Design and document test cases and test data</li><li>Perform testing and document defects</li><li>Report test results</li><li>Participate in defect triage and prioritization</li><li>Conducting retest after bug fixes</li></ul> |  

## 5.2. Test tools
| Tool name   | Purpose                                                                          |
| ----------- | -------------------------------------------------------------------------------- |
| Jira        | Task and bug tracking                                                            |
| Git         | Version control for managing changes to source code and test scripts             |
| GitHub      | Remote repository for storing code, test documentation, and collaboration        |
| WebdriverIO | Framework for writing and executing automated end-to-end UI tests in the browser |

## 5.3. Test environment
| Device Type |  Model / Spec (Minumum)                                            | OS / Version        | Browser(s)                        |
| ----------- | ------------------------------------------------------------------ | ------------------- | --------------------------------- |
| Desktop     | PC with Intel Core i3 (10th Gen or later) or similar AMD, 8 GB RAM | Windows 10 or later | Chrome (latest), Firefox (latest) |
| Mobile      | Android device with 4 GB RAM (e.g. Galaxy A series)                | Android 10 or later | Chrome (latest)                   |
| Mobile      | iPhone X or later                                                  | iOS 16 or later     | Safari (latest), Chrome (latest)  |

# 6. Test documentation and deliverables
| Artifact to be provided  |  Responsible role(s) | Frequency (delivery time)      | Method of delivery                                      |
| ------------------------ | -------------------- | ------------------------------ | ------------------------------------------------------- |
| Test plan                | Test lead            | Once, before beginning testing | Publish as wiki page on the project's GitHub repository |
| Test cases               | Tester               | Before testing starts          | Pushed to the project's GitHub repository               |
| Bug reports              | Tester               | Upon finding a bug             | Publish in Jira                                         |
| Test result reports      | Test lead            | After finishing testing        | Pushed to the project's GitHub repository               |