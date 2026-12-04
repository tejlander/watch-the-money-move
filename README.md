# Watch the money move! (JuniorNomics 9-11, Lesson 3)

This is the interactive for slide 14 of *How do banks work today?*

**Mini Middleville:** "Imagine Middleville had just five people." Fred's mum, the car dealer, Mr Kowalski, the grocer and the barber start with £5,000 between them. That total is Mini Middleville's money supply, and it's shown as the water in the bath and in the big navy box. Each person has a bar showing their bank account.

## Class mode (about 2 minutes, teacher on the board)

The screen shows the money supply, the bath and the five bars, with one wide **Start** button underneath. Each question opens in a pop-up over the town (the town greys out but stays visible), one question at a time:

1. **The bank lends Fred's mum £5,000.**
   - Big picture, one line, then "What will the money supply be after this?" There's a "Now: £5,000" hint and three amounts to choose from: lower (crimson), the same (cyan) and higher (green).
   - "Will anyone end up with less money?" Yes / No.
   - **Make the loan**: the pop-up closes, the tap runs, the bath and Mum's bar rise together, the money supply counts up to £10,000, and "Owes £5,000" appears under Mum.
2. **Mum pays the car dealer £5,000.** Same two questions. If the class says yes, the pop-up asks them to tap the person who will have less (five portraits). Then **Mum pays**: coins move from Mum's bar to the dealer's, and the money supply stays at £10,000.

**Wrong answers (both modes):** the wrong sound plays instead of the click, that choice greys out, a one-line message says what really happens, and the right choice glows gold. Pupils then tap the right one to carry on.

**Sounds:** every button clicks, except a wrong answer, which plays the wrong sound. The correct sound plays only when the result appears under the town after the animation, and only if both predictions were right first time. Otherwise the ticks and crosses appear without a sound.

There are no points and no fanfare in class mode. A short ticked/crossed result line appears under the town after each round. **Finish** shows the two rules, with buttons for Explore mode or Play again.

## Explore mode (pairs or 1:1)

Every step opens in the same pop-up, so there's no scrolling:

1. **Someone pays** or **The bank lends**.
2. Tap who pays and who gets it (or who borrows), then pick an amount.
3. "What will the money supply be after this?" A "Now: £…" hint shows the current total, and they pick one of three amounts.
4. "Will anyone end up with less money?" (and tap who).
5. Press the button to watch it happen.

They score ⭐ for each prediction they get right first time. A corrected answer earns no star. **Finish** gives a medal based on the *share* of predictions they got right: gold for 80% or more, silver for 60%+, bronze for 40%+. Playing for longer doesn't count for more. The fanfare plays here only.

## Sounds

The house click, correct, wrong, coins, ka-ching and fanfare sounds are used, plus `Tap_Running.mp3` (Mixkit free sound library) while the tap runs.

## What the model simplifies

- Mini Middleville is make-believe. Only five people are counted, so one loan makes a big difference.
- Debts are shown under people's faces, never in the bath.
- Banks' own Bank of England accounts are left out; they come in next lesson. Repaying a loan isn't modelled.
- The £ markings sit on a ruler beside the bath rather than on it. The bath tops out at £15,000 and each bar at £10,000. These are just the size of the pictures, not rules about lending.

## Art

- **Character portraits, title picture and medals:** made with OpenAI GPT Image 2.6, using the deck's own illustrations as references.
- **Empty bath:** Leonardo.
- **Bank and tap:** from the deck.
- The water, £ signs, stream, bubbles and coins are animated in code, so the level always matches the numbers.

## Deploying

Upload everything in this folder to the repo or Cloudflare root, then link the slide-14 button to it. `index.html` is the entry point.

## Tested

- Chrome:
  - Landscape: 1280×800, 1366×768, 1920×1080, 1024×768
  - Portrait: 768×1024, 810×1080, 820×1180
- WebKit (Safari's engine): 768×1024 and 1280×800
- Both modes were played all the way through. The money supply equalled the sum of the five balances at every step, nothing spilled off the screen, and there were no script errors.
