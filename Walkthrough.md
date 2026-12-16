# Xiao Card Studio | Walkthrough notes

Use these as speaking notes. Show the version you actually submit. Give your own explanation of the design and name the checks you personally tried. The suggested pace is about three minutes. Adapt the examples to what you actually demonstrate.

## The problem · 20 seconds

A card designer can try the same card in several decks. If the designer copies the card details into a different sheet for each deck, a small balance change is easy to miss. Xiao Card Studio keeps one record per card. Each deck points to that record and stores how many copies it uses.

## Create and check a card · 45 seconds

Start with the 18 cards from a fresh setup. Three are rewards, so only 15 can go into a starting deck. Open Characters. Create a test character named River and select Water. Add a card called Morning Mist for River. Choose Defense. Use a short effect like “Give one ally 3 shield.” Try a negative cost. Show the error and correct the cost to 2. Save, then find the card again.

## Build a deck · 45 seconds

Open Decks and create a deck called Mist Trial. Add two copies of Morning Mist and one copy of Borrowed Spring Wind. This last card costs zero. The deck has three cards but only two different card names. The total cost is four, so the average is 1.3 on screen. Show where the chart counts both copies. Save the deck, go back to the library and change Morning Mist to cost 1. Reopen the deck. The total drops to two and the average becomes 0.7 on screen.

## Follow a save · 30 seconds

Show the architecture diagram and the relationship diagram. When the designer saves, React sends the changes to a Next.js API route. The server checks the input and uses Prisma to write the changes to PostgreSQL. The browser then shows the saved data. The DeckCard table connects decks and cards. Each pair appears only once, with a quantity. A deck can have up to 20 cards, including copies.

## Prove the data is still there · 35 seconds

Refresh the page first. In the project directory, run `docker compose restart`. Wait for the app to respond, reload and open Mist Trial again. Show the same three copies, owner names and updated cost. PostgreSQL keeps its files in a named volume. The restart keeps that volume. Try deleting Morning Mist while the deck still uses it. Explain the conflict. Then remove the test deck, the test card and the test character, in that order.

## Development review · 20 seconds

One issue only showed up in the browser. The API tests passed, but clicking View cards crashed the page. The page expected a list called cards. The API put the list inside the character object. After the change, each character showed six cards. Show the Viber exchange and explain which checks you tried personally.
