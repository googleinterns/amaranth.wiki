## Cleaning Process

1. Drop rows which have any of the following fields missing:
   - description (name of dish)
   - name (name of nutrient being measured)
   - amount
   - unit_name
2. Drop any duplicate rows.

# Calories

## Statistics

271625 records

| Metric | Calories (Cals per 100g of food) |
| --- | --- |
| Mean | 268.324475 |
| Standard Deviation | 206.303202 |
| Minimum | 0 |
| 25% percentile | 100 |
| 50% percentile | 266 |
| 75% percentile | 400 |
| Maximum | 37600 |

## Distribution

![Calorie Distribtion in FDC Dataset](https://github.com/googleinterns/amaranth/blob/master/docs/img/fdc-calorie-dist.png?raw=true "Calorie Distribution in FDC Dataset")

![Kernel Density Estimate of Calories in FDC Dataset](https://github.com/googleinterns/amaranth/blob/master/docs/img/fdc-calorie-density.png?raw=true "Kernel Density Estimate of Calories in FDC Dataset")

### What is "Low Calorie" and what is "High Calorie"?

Based on these graphs, we have chosen to define these terms as follows:

| Calorie Label | Calorie Range (Cals per 100g of food) |
| --- | --- |
| Low-Calorie | 0 to 100 |
| Average-Calorie | 100 to 300 |
| High-Calorie | 300 and up |

You may have noticed that an "Average Calorie" label was also added to the table. This is because many foods are neither high nor low calorie, and our machine learning model should be able to infer that as well.

#### Reasoning

Typically, local minima on a Kernel Density Estimate plot are good places to separate 1-dimensional data, so we tried to place separators close to areas like that. There were many local minima to choose from, so we also took into account how much food the average person eats in a day. We chose our calorie thresholds based on the average person eating about 2kg of food per day, which yields the following daily caloric intakes for each label:

| Calorie Label | Daily Caloric Intake (Cals/day) |
| --- | --- |
| Low-Calorie | 0 to 2000 |
| Average-Calorie | 2000 to 6000 |
| High-Calorie | 6000 and up |

Of course, this is a very rough estimate of what "High Calorie" and "Low Calorie" mean. There are a number of factors at play here, not least of which that most people eat foods with a variety of calorie density. Things like gender and activity level of the individual can also have an impact on these numbers.