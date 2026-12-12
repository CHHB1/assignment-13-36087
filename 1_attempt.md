# Pre-AI Attempt

## Statistics

Data from the two cities have been combined, resulting in 24 observations for each item. The percentage change compares the average across both cities on 1 January 2026 with the corresponding average on 19 March 2026.

| Item | Average (PKR/kg) | Middle value (PKR/kg) | Change, first to last |
|---|---:|---:|---:|
| Oil B | 324.83 | 324.00 | 15.28% |
| Pulse C | 205.92 | 206.00 | 3.69% |
| Staple A | 111.17 | 111.75 | 12.98% |
| Sweetener D | 166.75 | 166.75 | 19.41% |

## Sweetener D: effect of the flagged entry

The entry marked is for Sweetener D in City 1 on 22 January 2026. Its value in the cleaned dataset is PKR 157.50. In the version showing the flagged value, this amount is replaced by the earlier flagged figure of PKR 9,999. Since PKR 9,999 does not appear in the current file, this version is a recreated example, not an actual recorded observation.

| Sweetener D | Average (PKR/kg) | Middle value (PKR/kg) |
|---|---:|---:|
| Cleaned (157.50) | 166.75 | 166.75 |
| With flagged entry (9,999) | 576.81 | 167.75 |
| Shift | +410.06 | +1.00 |

**Note:** The mean changes by a larger amount than the median because the mean uses every observation in its calculation and is therefore more affected by extreme figures and outliers. The median, however, is determined by the central value once the data are arranged in order, so unusual high or low figures have less influence on it.

## Reviewer's observations

**O:** The practice dataset contains four staple items across two cities, with twelve weekly dates from 1 January through 19 March 2026.  
**O:** When the two cities are considered together, Oil B has the greatest average price (PKR 324.83/kg), whereas Staple A has the smallest (PKR 111.17/kg).  
**O:** Sweetener D has the largest increase in the combined city average between the first and final dates (19.41%); Pulse C has the smallest increase (3.69%).  
**O:** For each item, the average price in City 2 is higher than the average in City 1.  
**E:** One possible explanation for the gap between the cities is that their price series start at different levels and continue to remain separated, although the dataset does not explain why.  
**E:** The increases may point to a general upward movement in this practice dataset, but the numbers alone cannot identify what caused it.  
**O:** Sweetener D's average and middle value are both PKR 166.75. If the flagged value of PKR 9,999 is put back, the average rises to PKR 576.81 and the middle value becomes PKR 167.75.  
**E:** A single unusually large or small observation can substantially affect the average. The middle value is based on the ordered position of the observations, so showing both measures provides a more complete view of the dataset's centre.  
**O:** The dataset identifies itself as practice material for teaching and not as actual PBS data.  
**O:** For every item, the average price on the last date is above its average price on the first date.  
**E:** The percentage increases are not the same across the four items; therefore, it would be inaccurate to say that every price increased by an equal amount.
