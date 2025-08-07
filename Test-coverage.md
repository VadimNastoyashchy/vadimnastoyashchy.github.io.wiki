# Test coverage
| Feature    | Smoke | Regression | Performance | Accessibility | Total | 
| ---------- | ----- | ---------- | ----------- | ------------- | ----- | 
| Homepage   | 2     | 5          | 1           | 1             | 9     |  
| Header     |       |            |             |               |       |     
| Footer     |       |            |             |               |       |     


# List of test cases

## Homepage
|  Name                                                                         | Type               | Comment     |
|-------------------------------------------------------------------------------|--------------------|-------------|
| Verify user can open and read latest post                                     |  Regression, Smoke |             |
| Ensure the home page displays preview posts with correctly functioning links  |  Regression, Smoke |             |
| Verify pagination is navigate correctly                                       |  Regression        |             |
| GA Event is triggered from the Home Page                                      |  Regression        |             |
| Complete Page Performance                                                     |  Performance       |             |
| Check image load times are within acceptable limits                           |  Performance       |             |
| Verify rapid page switches using pagination                                   |  Performance       |             |

## Header
|  Name                                 | Type       | Comment |
|---------------------------------------|------------|---------|
| Is visible and contains working links | Regression |         |
| Verify "click on logo functionality"  | Smoke      |         |

## Footer
|  Name                                 | Type       | Comment |
|---------------------------------------|------------|---------|
| Is visible and contains working links | Regression |         |
