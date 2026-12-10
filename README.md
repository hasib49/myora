# Myora

A simple gym and diet planner that works in the phone browser. No sign-up, no server.

Enter your height (feet and inches), weight, age and goal. Myora shows:

- Your BMI and a healthy weight range
- Daily targets: calories, protein, carbs, fat, fiber, water, sugar and salt
- A weekly workout plan for home, home with dumbbells, or the gym
- A one-day meal plan, Bangladeshi food or international food, sized to your usual plate
- 64 exercises by muscle, with steps, tips, common mistakes and YouTube form links
- 9 animated exercise demos (side, front, back and spin views)

All your data stays in your own browser (localStorage). Nothing is uploaded.

## Run it

Open `index.html` in a browser. It is one file with no build step.
To publish: GitHub repo, Settings, Pages, deploy from the `main` branch.

## Data and sources

- Bangladeshi food values come mostly from the Food Composition Table for Bangladesh (INFS, University of Dhaka, 2013). Items marked with a dagger come from standard reference tables or typical product labels.
- Calorie targets use the Mifflin-St Jeor equation.
- Vitamin and mineral values are US reference intakes for adults 19 to 50.
- Fiber is 14 g per 1,000 kcal. Sugar and salt limits follow WHO advice.
- All exercise animations are drawn in code in this file. No copied animation files are used.

## Not medical advice

Myora gives general fitness and nutrition guidance for healthy adults. The numbers are estimates. Stop if something hurts. If you have a health condition, are pregnant, are under 18, or have had an eating disorder, talk to a doctor or dietitian first.

## Licence

MIT. See `LICENSE`.
