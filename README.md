# Tenzies

I built this dice game as part of Scrimba’s React course. Click a die to hold its value between rolls. You win when all ten dice show the same number and you’ve held them all.

## What I learnt

I learnt how to decide what to store in React state. I used `useState` to keep track of each die’s value, ID and held status. That gave me everything I needed to work out whether the player had won on each render.

- **Components and props** — I built one reusable `Die` component. Each die gets its value, held status and click handler from `App`.
- **Updating state** — I used the previous state, `map()` and the spread operator to reroll only the dice the player hadn’t held, leaving the original array unchanged.
- **Stable keys** — I generated an ID for each die with `nanoid`. Even when two dice show the same number, React can tell them apart and my click handler can target the right one.
- **Conditional rendering** — I used `every()` to check that all dice were held and their values matched. When both checks pass, the game shows confetti and the Roll button changes to New Game.
- **Layout and styling** — I used CSS Grid to arrange the dice in two rows of five, Flexbox to centre the game and a green background to show which dice are held.

## Run locally

```sh
npm install
npm start
```
