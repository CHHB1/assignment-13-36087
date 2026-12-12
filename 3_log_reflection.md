# AI Review, Transcript and Reflection

## A. Instruction given to the AI

> Please review the analysis I have written about the summary statistics for the practice teaching dataset. My request is limited to improving the writing already present. Correct issues involving grammar, spelling, punctuation, sentence structure and presentation, while preserving my intended meaning and academic tone. Identify statements that are unclear, inconsistent with one another or potentially inaccurate, but do not interpret the figures on my behalf, create new explanations, develop arguments or write conclusions for me. Whenever you identify an issue, describe what it is and explain its significance so I can make the correction myself. Keep my reasoning unchanged and do not add content that I have not supplied. Any reference to the figures must continue to describe them as practice teaching data, not as authentic PBS price observations.

## B. Verification log

I reviewed the AI's analysis sentence by sentence and marked each statement with a colour. Green indicates that the figure can be checked and reproduced using the dataset. Orange identifies wording that makes a claim beyond what the figures establish. Red indicates that the statement suggests a cause-and-effect relationship or refers to information that the file does not contain.

| # | AI sentence (summarised) | Colour | How I verified it | Outcome |
|---|---|---|---|---|
| 1 | Combining the results reveals variation in price levels as well as in the rates of change. | Green | Checked the item averages and percentage movements shown in the summary results | Kept |
| 2 | Oil B records the greatest average price (PKR 324.83/kg), while Staple A records the lowest (PKR 111.17/kg). | Green | Calculated again using `groupby("item")["price"].mean()` | Kept |
| 3 | The biggest increase from the first date to the last belongs to Sweetener D (19.41%), rather than Oil B. | Green | Calculated each item's two-city average for every date, then used the change formula for all four items | Kept |
| 4 | Pulse C has the least increase, at 3.69%. | Green | Repeated the same calculation | Kept |
| 5 | The average and the middle value provide different ways of describing the centre of the data. | Green | Compared the statement with the formulas in `2_work.ipynb` | Kept |
| 6 | Every observation contributes to the average, which can be influenced by extreme figures; the middle value identifies the central observation. | Green | Sweetener D after inserting PKR 9,999: average 166.75 → 576.81, middle value 166.75 → 167.75 | Kept |
| 7 | After combining the cities, the averages and middle values are close, meaning the two measures give a broadly similar picture for these particular series. | Green | The greatest difference between an average and middle value is 0.83 (Staple A) | Kept for these series only |
| 8 | This alone is not evidence that the average will always represent the typical price. | Green | A logical qualification consistent with sentence 6 | Kept |
| 9 | For every item, City 2 records a higher average than City 1. | Green | Recalculated using `groupby(["item", "city"])` | Kept |
| 10 | The dataset indicates that prices differ between the cities, but it does not provide a reason for the difference. | Green | The file contains only date, item, city, price, unit and label fields | Kept |
| 11 | The increases show the change across two dates, but they do not explain the reasons behind the price movements. | Green | Verified using the same check as sentence 10 | Kept |
| 12 | These figures belong to a practice teaching dataset rather than actual PBS observations and therefore should not be presented as official statistics. | Green | Confirmed by the `data_label` column | Kept |

None of the sentences needed to be corrected. I carried out all the checks in `2_work.ipynb`.

## C. Classmate dialogue

**AI Roleplay: Confused Classmate**

**Classmate:** Why do we need to use both the average and the middle value? Isn't the average the best measure for showing a typical price?

**Me:** Not in every situation. To calculate the average, we add all the prices and divide the total by the number of observations. Because of this, unusually high or low figures can affect it.

**Classmate:** But why does that matter? An average is still an average.

**Me:** A single extreme price can pull the average upwards and make the overall prices seem higher than what most people pay. The middle value, on the other hand, identifies the central price and is not influenced as much by extreme figures.

**Classmate:** In what situation would the middle value be the better option?

**Me:** That depends on the data. If prices remain fairly consistent and there are no extreme observations, the average can describe the typical price accurately. However, when a small number of unusual prices are included, the middle value may provide a more representative result.

**Classmate:** Does that mean the average has no real use?

**Me:** No, both statistics serve a purpose. The average takes all observations into account, whereas the middle value identifies the centre after the data have been sorted. Which one is more appropriate depends on the distribution of the figures.

**Classmate:** Then why don't we just include both of them?

**Me:** We can, and reporting both can make the results clearer for readers. But when only one measure can be selected, we should first consider whether extreme observations are affecting the average.

**Classmate:** For example, if most prices are around Rs. 100 but one price is Rs. 500, could the average become higher than the price most people actually pay?

**Me:** Yes. In that situation, the middle value would probably give a better indication of the typical price because that one unusually high observation has much less effect on it.

**Classmate:** I think I understand now. We cannot automatically treat the average as the typical price; we need to examine the data first.

**Me:** Exactly. We should not assume that one measure is always more suitable than the other. The data should guide our decision about which statistic to present.

**Classmate:** That makes sense. I used to think that "average" and "typical" meant the same thing, but extreme values can make them different.

## D. Reflection

In my initial draft, I included one statement that went beyond what the available evidence could confirm. I wrote that the change from the opening date to the closing date "may reflect a general upward movement." However, looking only at two dates does not tell us what happened during the ten weeks in between. I also incorrectly identified the most expensive item. Oil B actually has the highest average price, at PKR 324.83 per kg, while Sweetener D ranks third, with an average of PKR 166.75. Recalculating the averages for each item helped me identify this error.

The dataset contains no information about transport, taxes, shortages or demand. For that reason, any suggested reason behind the differences between the cities or the price increases would be speculation. The `data_label` field identifies the figures as practice teaching data, so I made sure my comments remained limited to what this dataset shows.

The Sweetener D example also highlights why the average should not automatically be considered the typical price. A single extreme observation increased the average by PKR 410.06, whereas the middle value changed by just PKR 1.00.

## E. Use and verification note

I recalculated all the figures using `teaching_prices_clean.csv`. For the comparison that includes the flagged value, I replaced PKR 157.50 in the Sweetener D, City 1 entry dated 22 January with PKR 9,999. This replacement figure does not appear in the current dataset. I used the AI-generated response as material for review rather than presenting it as my own original note. I did not provide any personal or confidential information to an AI tool.
