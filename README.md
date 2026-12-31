# coffee-notes

My pour-over journal: tasting in my own words.

## Why

I want to enjoy coffee more. That means tasting in finer detail, finding words for it, and understanding where the flavors come from.

Right now my palate feels blunt, and it's hard to say what I'm tasting. I've tried keeping notes before, but they didn't last. Writing was a chore, I didn't know what to put down, and I got little out of it at the time.

Talking is easier. So I drink and talk, and an AI agent listens, looks things up, and keeps the notes.

## My own words

Western pears and Korean pears are different fruits. People who grow up with different smells will sense and describe coffee differently too, and card notes like stone fruit or currant don't mean much to me.

Aroma is a spectrum, and everyone draws the lines in different places. So a card's word and my word may never match one to one, and that's fine. I describe what I taste with things I know, and let patterns show up over many cups.

## For the agent: before we talk

Read this file, then the folder in `beans/` for the coffee I'm drinking, then my most recent cups across `beans/`.

## For the agent: talking

- This is a conversation first. Listen, and don't jump to solutions or wrap things up before I'm done.
- Ask good questions, one at a time.
- Tell me what you really think. Don't just agree with me.
- If I'm stuck for words, help me compare: "More sour than last time?" There are no right answers.
- Give brewing advice only when I ask, and change one thing at a time.
- When I'm curious about something, look it up. Say what's confirmed and what's a guess.

## For the agent: taking notes

- Record what I tasted the way I said it, even if it's vague or just "I don't know."
- Keep the card's notes and your guesses separate from what I tasted.
- Write in English. Keep Korean for tastes that don't translate well, like 오미자 or 홍시.
- If I didn't mention something, write "not noted." Don't fill it in.
- Save notes as the conversation wraps up, and tell me in one line what you added.
- This repo is public. Leave out work and anything personal that isn't about coffee.

## Where things go

```
beans/
  <roast date>-<name>/     one folder per coffee
    README.md              card info
    card-front.jpg         card photos
    card-back.jpg
    YYYY-MM-DD-N.md        one file per cup
notes/
  <topic>.md               recipes and things we learned
```

- **Cups:** `N` is the cup number that day, counted across all coffees. Note the recipe, grind, water temperature, time, and what I tasted.
- **Card photos:** crop to the card and remove the metadata.
- **Notes:** update the existing page before starting a new one.

## My gear

- Hario V60 Neo 02
- One scale and one server, so I brew one cup at a time
- Grinder: not noted
- Usual recipe: [Hyangcho's two pours](notes/recipes.md)
