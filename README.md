# food-agent

Tell the app what you ate in plain English. It finds the calories and macros for each food and adds them up.

Status: design stage. No code yet.

## Version one

1. You type a message like "I had a porotta and a Premier Protein."
2. The AI picks out each food.
3. Java checks the database for each one. If the food is saved, the app skips the API call.
4. For a new food, the AI looks up the macros. It asks you about serving size when it needs to.
5. Java saves the new food and adds up the total.
