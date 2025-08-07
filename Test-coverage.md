# Test coverage
| Feature    | Smoke | Regression | Performance | Accessibility | Total | 
| ---------- | ----- | ---------- | ----------- | ------------- | ----- | 
| Homepage   | 2     | 4          | 3           | 2             | 11    |  
| Header     | 1     | 1          | 0           | 1             | 3     |     
| Footer     | 0     | 1          | 0           | 1             | 2     |     


# List of test cases

## Homepage
|  Name                                                                         | Type              | Comment     |
|-------------------------------------------------------------------------------|-------------------|-------------|
| Verify user can open and read latest post                                     | Regression, Smoke |             |
| Ensure the home page displays preview posts with correctly functioning links  | Regression, Smoke |             |
| Verify pagination is navigate correctly                                       | Regression        |             |
| GA Event is triggered from the Home Page                                      | Regression        |             |
| Complete Page Performance                                                     | Performance       |             |
| Check image load times are within acceptable limits                           | Performance       |             |
| Verify rapid page switches using pagination                                   | Performance       |             |
| Ensure no critical accessibility issues on public-facing pages                | Accessibility     |             |
| Check for WCAG A or AA level violations                                       | Accessibility     |             |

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
|  Name                                         | Type          | Comment |
|-----------------------------------------------|---------------|---------|
| Verify functionality and link navigation      | Regression    |         |
| Navigation to the Home page from the side bar | Regression    |         |
| Main Page Response after Sidebar Navigation   | Performance   |         |
| Check navigation menu accessibility           | Accessibility |         |