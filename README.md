# Goal to Percentage Calculator

Turning progress towards a goal into a percentage makes it easy to see how far you have come and how much remains. If you have saved, written, run, raised or completed 750 units of a 1,000-unit target, you are 75% of the way there. This repository explains the method, gives practical examples, and includes a lightweight calculator built with HTML, CSS and JavaScript. For a fast result, use this [goal to percentage calculator](https://percentagedecreasecalculator.com/goal-to-percentage/) and enter your current progress beside the full goal target.

## What does goal percentage mean?

A goal percentage expresses current progress as a share of a chosen target. It is used for savings plans, fundraising, fitness training, reading challenges, study targets, sales quotas, project milestones and habit tracking. A percentage gives a common scale when goals have different sizes: completing 30 of 40 lessons and 300 of 400 tasks both represent 75%. It also helps with motivation and planning, because the remaining share is simply 100 minus the percentage complete. The measure is only meaningful when the target is clear and progress is counted in the same units as that target.

## Goal to percentage formula

The formula is:

**Goal percentage = current progress / goal target x 100**

Divide the amount completed so far by the full target, then multiply the decimal by 100. If progress exceeds the target, the result is greater than 100%, which correctly shows that the goal has been surpassed. If progress is zero, the result is 0%. The target must be greater than zero, because division by zero has no meaningful percentage. Keep units consistent: do not divide metres completed by a target stated in kilometres without converting one of the figures first.

## Worked examples

### Example 1: 750 out of a 1,000 goal

Divide 750 by 1,000 to get 0.75. Multiply by 100 and the result is **75%**. The remaining amount is 250 units, or 25% of the target.

### Example 2: 36 out of 48 sessions

Suppose you have attended 36 of 48 planned training sessions. Calculate 36 / 48 = 0.75, which is also **75%**. The same percentage can describe very different activities when the underlying ratio is identical.

### Example 3: 1,260 out of a 1,200 target

If a fundraiser reaches 1,260 against a 1,200 target, 1,260 / 1,200 = 1.05. The goal percentage is **105%**, meaning the target has been exceeded by 5%, or 60 units.

### Example 4: 83 out of 250 pages

Reading 83 of 250 pages gives 83 / 250 = 0.332, or **33.20%**. There are 167 pages remaining, which may be more useful for planning the next reading session.

## How to use the calculator

Open `index.html` in a browser. Type your current progress into the first field and the complete goal target into the second field. Select calculate to see the percentage complete, rounded to two decimal places. Use the same unit in both fields, such as pounds saved and pounds targeted, kilometres run and kilometres planned, or tasks finished and tasks required. Update the progress figure as you advance. If you revise the target, the percentage changes immediately, so note the original and revised goals when reporting progress to other people.

## Common mistakes

One common mistake is reversing the division and calculating target divided by progress, which produces an inflated and misleading figure. Another is mixing units, such as entering minutes completed against an hours-based target. People also sometimes cap results at 100% even after passing the goal; capping may suit a progress bar, but the true percentage can exceed 100%. Do not confuse percentage complete with percentage remaining. At 75% complete, 25% remains. Finally, a high percentage does not guarantee that the hardest work is done. The final portion of a project may take longer than earlier stages, so use the percentage alongside time and quality checks.

## Frequently asked questions

### How do I convert progress towards a goal into a percentage?

Divide current progress by the goal target and multiply by 100. For example, 750 / 1,000 x 100 = 75%.

### What percentage remains after reaching 75% of a goal?

Subtract 75 from 100 to get 25%. In the 750 out of 1,000 example, that remaining quarter equals 250 units.

### Can goal progress be more than 100%?

Yes. Passing the target gives a result above 100%. Reaching 1,260 against a 1,200 target is 105%.

### What if my goal changes?

Recalculate using the new target and explain the change. Keeping the old percentage beside the revised one prevents confusion about whether progress itself changed.

### Should I round goal percentages?

Whole percentages are clear for dashboards and motivation. Two decimal places are useful for large targets, financial reporting or close comparisons.

## About this project

This dependency-free project demonstrates accessible labels, simple validation and percentage arithmetic in plain JavaScript. Open the HTML file, test the examples, and adapt it for savings, study, fitness or project tracking.
