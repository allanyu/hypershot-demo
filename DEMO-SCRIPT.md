# Hypershot demo script

Sample site: Ember Coffee. Runtime: about 3 minutes.
Each step has what you do, and what you say. Read the "Say" lines out loud.

## Before you record

1. In Terminal, run `cd ~/Desktop/hypershot-demo && npx live-server`.
2. Put the browser with the site on the left half of the screen.
3. Click the Hypershot icon in the menu bar.
4. Click `Open Hypershot`.
5. Put the Hypershot window on the right half of the screen.

## 1. Connect the project

> **Say:** "This is a small coffee shop site. It lives in a GitHub repo on my Mac. Let's change it without opening a code editor."

1. In the Hypershot window, click `+` next to `Projects`.
2. Select Desktop > hypershot-demo.
3. Click `Choose`.
    - Viewers see: `~/Desktop/hypershot-demo` and the branch `main` in the header.

> **Say:** "I point Hypershot at the folder. It's already a GitHub repo, so Hypershot knows the branch."

## 2. Pick an agent

1. In the right panel, find `Pick an agent. Your next cards use it too.`
2. Click `Claude Code`.
    - Viewers see: the Claude Code chat starts in the right panel.

> **Say:** "Hypershot doesn't bring its own AI. It uses the coding agent I already have. Claude Code here, but Codex, Gemini, or any agent CLI works too."

## 3. Screenshot and run

> **Say:** "Now I just point at what I want to change."

1. Press the Hypershot screenshot hotkey.
2. Drag a box around the orange `See the menu` button.
3. Type: `Make this button dark green with rounded pill corners`
4. Press ⌘↩.
    - Viewers see: a new card in `Active` while the agent works.

> **Say:** "That's it. A card shows up, and my agent edits the real code."

5. Wait for the card to finish.
    - Viewers see: the browser reloads. The button is now a green pill.

> **Say:** "No code editor. I took a screenshot and said what to change."

## 4. More screenshots

> **Say:** "I don't have to wait. I can keep going."

### Headline
1. Press the screenshot hotkey.
2. Drag a box around the headline.
3. Type: `Change the headline to "Coffee worth waking up for."`
4. Press ⌘↩.

### Menu cards
1. Press the screenshot hotkey.
2. Drag a box around the menu cards.
3. Type: `Add a card: Matcha Latte, "Whisked to order.", $6.`
4. Press ⌘↩.

### Dark mode
1. Press the screenshot hotkey.
2. Drag a box around the whole page.
3. Type: `Make the whole page dark: near-black background, light text, keep the orange accent`
4. Press ⌘↩.
    - Viewers see: three cards work at the same time.

> **Say:** "Three changes, running at the same time. Each one is its own card."

5. Wait for all cards to finish.
    - Viewers see: new headline, a Matcha Latte card, dark page.

## 5. Commit and push to a new branch

> **Say:** "I like it. Let's ship it on a new branch."

1. In the Hypershot header, click `main`.
2. Click `New branch…`.
    - Viewers see: the CLI panel opens with `git switch -c ` typed in.
3. Type: `demo-redesign`
4. Press Return.
5. Click `Commit All`.
    - Viewers see: the cards move to `Committed`.

> **Say:** "Every card becomes a real Git commit, with a message written for me."

6. In the header, click `Push … to demo-redesign`.
7. In the list, click `Push … commits`.
8. In the browser, open github.com/allanyu/hypershot-demo.
9. Click the branch menu. Select `demo-redesign`.
    - Viewers see: the new commits on GitHub.

> **Say:** "Screenshot, prompt, commit, push. That's Hypershot."
