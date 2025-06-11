# Test Plan

**Project name**: Vadym Nastoiashchyi Personal Blog  
**Project ID**: VNPB  
**Created by**: Serhii Honcharuk  
**Version**: 1.0  

# Table of contents

1. [Introduction](#introduction)
2. [Scope of testing](#scope-of-testing)
3. [Quality and acceptance criteria](#quality-and-acceptance-criteria)

# 1. Introduction

This document outlines the approach and methodologies the testing team will use to plan, organize, and execute testing for the Personal Blog Website project. The objective of this plan is to define the testing strategy, scope, resources, schedule, and deliverables required to ensure the system under test meets the expected quality standards.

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

# Quality and acceptance criteria
## Acceptance criteria
**Home page (Blog feed)**:
- Displays a list of posts sorted by date (newest first).
- Each post preview includes title, preview image, date of publication, and estimate time to read.
- Clicking post preview navigates to the full post page  

**Header**:
- Visisble and consistent on all pages
- Includes logo, menu button, and search icon

**Footer**:
- Visisble and consistent on all pages  
- Displays copyright notice and social media icons

**Newsletter**
- Users can submit an email address to subscribe

**Search**
- Users can search blog posts by keyword
- Search results displays only posts that contain entered keyword

**Blog post page**
- Displays the full contend of a post
- Users have an option to subscribe to newsletter
- Includes comments section, where users authentificated via their GitHub accounts can comment the post
- Has links to similar usefull posts

**Side navigation menu**
- Slides in from the left side of the screen when triggered both on desktop and mobile
- Contains links and buttons that represent different sections of the website
- Clicking links/button navigates the users to corresponding pages

**About page**
- Displays the blog author's photo, biography, and contact information

## Quality criteria
- Design is consistent across all pages (fonts, color scheme, spacing)
- UI is intuitive with clear labels
- Pages load within 2 seconds under normal conditions
- Elements are responsive and adapt to desktop and mobile screens without overlapping
- All test is readable with sufficient contrast
- All features work correctly on major browsers (Chrome, Firefox, Safary)
- No broken links, images or unresponsible buttons
- No critical or major-severity bugs left unresolved