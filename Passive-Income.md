passiveIncome.ts

- Contains the system for giving players passive resources deposited directly into their inventory.
- Gives a set amount of resources per camp captured at a set interval to every player on the corresponding team.
    - Note: A team base counts as a campfire in this case so players always get some passive income
- contains methods to:
    - give passive income if possible (checks if it's been enough time since the last update)
    - update player resources (given a player, checks how many camps his team has and gives resources accordingly)
