# Block Quest

A screen-time reward app for a 7-year-old. He earns screen time by doing real activities, and a grown-up confirms the ones done away from the screen.

## How it works

- **Opening balance:** the bank starts at 60 minutes every morning. Unused minutes don't carry over.
- **Earn minutes (no daily limit, activities can be repeated):**
  - 30 min, confirmed by a grown-up: Coloring (activity book), Handwriting (activity book), Jump rope (25 jumps), Tie my laces, Play ball (15-minute timer)
  - 10 min: Number fun (in-app sums), Word builder (in-app missing letter), Read a book
  - 5 min: Tidy up
- **Coke rule:** a strict limit of 2 a day. Each Coke costs 30 minutes.
- **Water:** each glass wins back 15 of the minutes lost to Coke. Up to 3 glasses a day count. With nothing to win back, a glass earns +2 minutes.
- **Fizz champ:** fewer than 2 Cokes in a day gives +5 minutes the next morning.
- **Screen tab:** spend minutes in chunks of 5 to 30 with a countdown and a bell. Stopping early saves the unused minutes.
- **Grown-ups tab (PIN, starts as 1234):** approve activities, adjust minutes, undo or log a Coke, see 7-day history, and change the rules and PIN.

## Running it

It's a single self-contained `index.html` file. Open it in any browser.

When hosted as a Claude artifact it saves progress to the viewer's Claude account (`db` capability) and reads instructions aloud (`tts` capability). Opened as a plain file, it saves to the browser's localStorage.
