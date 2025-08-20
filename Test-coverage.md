# Test coverage by feature
| Feature       | Smoke | Regression | Performance | Accessibility | Total | 
| ------------- | ----- | ---------- | ----------- | ------------- | ----- | 
| Homepage      | 2     | 5          | 3           | 2             | 12    |  
| Header        | 1     | 1          | 0           | 1             | 3     |     
| Footer        | 0     | 1          | 0           | 1             | 2     |
| Side Menu     | 0     | 4          | 1           | 1             | 6     |    
| Search        | 1     | 8          | 0           | 0             | 9     | 
| Post page     | 1     | 1          | 1           | 0             | 3     |
| Mailchimp     | 0     | 1          | 0           | 0             | 1     |
| Giscus        | 0     | 2          | 0           | 0             | 2     |
| Related posts | 0     | 1          | 0           | 0             | 1     |
| Tag Archive   | 0     | 1          | 0           | 0             | 1     |
| About Page    | 0     | 1          | 0           | 0             | 1     |


# List of test cases

## Homepage
|  Name                                                                                                       | Type              | Comment     |
|-------------------------------------------------------------------------------------------------------------|-------------------|-------------|
| Verify user can open and read latest post                                                                   | Regression, Smoke |             |
| Ensure the home page displays preview posts with correctly functioning links                                | Regression, Smoke |             |
| Verify that posts on the home page are displayed in the correct chronological order (from newest to oldest) | Regression        |             |
| Verify pagination is navigate correctly                                                                     | Regression        |             |
| GA Event is triggered from the Home Page                                                                    | Regression        |             |
| Complete Page Performance                                                                                   | Performance       |             |
| Check image load times are within acceptable limits                                                         | Performance       |             |
| Verify rapid page switches using pagination                                                                 | Performance       |             |
| Ensure no critical accessibility issues on public-facing pages                                              | Accessibility     |             |
| Check for WCAG A or AA level violations                                                                     | Accessibility     |             |

## Header
|  Name                                     | Type          | Comment |
|-------------------------------------------|---------------|---------|
| Is visible and contains working links     | Regression    |         |
| Verify "click on logo functionality"      | Smoke         |         |
| Check header for accessibility violations | Accessibility |         |

## Footer
|  Name                                     | Type          | Comment |
|-------------------------------------------|---------------|---------|
| Is visible and contains working links     | Regression    |         |
| Check footer for accessibility violations | Accessibility |         |

## Side Menu
|  Name                                                                | Type          | Comment |
|----------------------------------------------------------------------|---------------|---------|
| Verify functionality and link navigation                             | Regression    |         |
| Navigation to the Home page from the side bar                        | Regression    |         |
| Verify menu opens and closes properly when clicking the menu icon    | Regression    |         |
| Verify menu auto-closes when navigating to another page via the menu | Regression    |         |
| Main Page Response after Sidebar Navigation                          | Performance   |         |
| Check navigation menu accessibility                                  | Accessibility |         |

## Search
|  Name                                                                    | Type              | Comment |
|--------------------------------------------------------------------------|-------------------|---------|
| Should return matching results for specific input                        | Regression, Smoke |         |
| Should close when clicking search icon again                             | Regression        |         |
| Should display correct results counter matching actual number of results | Regression        |         |
| Should show no results for empty input                                   | Regression        |         |
| Should show no results when input has no match                           | Regression        |         |
| Should handle input with special characters                              | Regression        |         |
| Should be case-insensitive when searching                                | Regression        |         |
| Should display search results with title and description                 | Regression        |         |

## Post page
|  Name                                        | Type              | Comment |
|----------------------------------------------|-------------------|---------|
| Verify user can open and read latest post    | Regression, Smoke |         |
| Measure time to open and display a full post | Performance       |         |

## Mailchimp
|  Name                                | Type       | Comment |
|--------------------------------------|------------|---------|
| User can subscribe to the newsletter | Regression |         |

## Giscus
|  Name                                                              | Type       | Comment |
|--------------------------------------------------------------------|------------|---------|
| Is loaded and displays elements                                    | Regression |         |
| Signed out user should not be able to leave reactions and comments | Regression |         |

## Related posts
|  Name                                                                        | Type       | Comment |
|------------------------------------------------------------------------------|------------|---------|
| Is visible on the page and contains working links to the 3 most recent posts | Regression |         |

## Tag Archive
|  Name                                                                    | Type       | Comment |
|--------------------------------------------------------------------------|------------|---------|
| User can open each tag archive from recent posts and see correct content | Regression |         |

## About Page
|  Name                                             | Type       | Comment |
|---------------------------------------------------|------------|---------|
| Is available and elements are present on the page | Regression |         |
