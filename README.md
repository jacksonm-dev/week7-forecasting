# Jackson Metcalf
# Week 7 Project: Quantitative AI Forecasting

## CSCI 130 Assignment 7: Forecasting Daily Order Volume

## MAE Results

| Model | MAE |
|---|---|
| Average | 28.59 |
| Naive | 14.25 |
| Seasonal naive | 8.99 |
| Linear regression | 14.58 |
| Regression + day of week | 6.59 |

## 1.2
**The yearly plot looks like a rising line. The 30-day plot shows something the yearly one hides. What is it, and why did the first plot hide it?**

The yearly plot isn't literally a steady line, but its overall trend rises. What it hides is that the ups and downs aren't just random: orders follow a regular cycle that repeats about every 7 days. In the 30-day plot, we can see this because the dips happen at about days 5, 12, 19, and 26, which are each 7 days apart. I think the weekly variable is responsible for this because it's a sine wave that finishes one full cycle every 7 days (the / 7) and moves orders up or down by as much as about 20 (the 20 *). The first plot hid it because it squeezes about 52 of these cycles into one graph, so they blur together and look like random noise, while the rise over the year stands out the most.

## 2.3
**Report all three MAEs in a table. Then say which won and why that one had an advantage the others did not.**

For the MAE's: mean absolute error, seasonal naive won because it had the lowest MAE of 8.99. I think this one had an advantage because naive only uses yesterday, and we can see in the graph how much it changes day to day. Average also performs bad because it guesses the same number every day, and again, we can see how much it changes day to day. Seasonal naive works because it takes a busy day from last week to this weeks busy day, or slow days from last weeks slow days. The `weekly` variable shows this trend in `/ 7` and seasonal works great with it.

## 3.2
**Report your own numbers. Then explain why the regression lost. What does a straight line through time know, and what can it not possibly see?**

My output for linear regression model mae was 14.58, which is worse than naive and seasonal naive. Linear regression lost because it predicts in a straight line. This straight line predicts the growth variable really well, but it cannot see the 7 day weekly cycle that shows up in the 30 day plot from 1.2, so it predicts an average weekday every day and misses the busy midweek and quiet weekend days.

## 4.2
**How close did you get to 6.0? And what does that tell you about how much room is left to improve?**

My model's MAE was 6.59, which is 0.59 off of 6.0, or about 10% above the ceiling. That gap is only about 0.6 orders per day. This tells me there is very little room left to improve: the model already knows the trend and the day of the week, so almost all of the remaining error is random noise that no model can predict. Trying to improve it further wouldn't be worth it.

[AI use](ai_use.md)