# Hypershot demo script

Sample site: Ember Coffee (`index.html`, `styles.css`, `cup.svg`). Runtime: about 3 minutes.

## Before you record

1. In Finder, open Desktop > hypershot-demo.
2. Double-click `index.html`. The site opens in your browser.
3. Put the browser on the left half of the screen.
4. Click the Hypershot icon in the menu bar.
5. Click `Open Hypershot`.
6. Put the Hypershot window on the right half of the screen.

## 1. Connect the GitHub repo

1. In the Hypershot window, click `+` next to `Projects`.
2. Select Desktop > hypershot-demo.
3. Click `Choose`.
    - Viewers see: `~/Desktop/hypershot-demo` and the branch `main` in the header.
    - Say: "This folder is a GitHub repo. Hypershot uses it as is."

## 2. Screenshot and run

1. Press the Hypershot screenshot hotkey.
2. Drag a box around the orange `See the menu` button.
3. Type: `Make this button dark green with rounded pill corners`
4. Press ⌘↩.
    - Viewers see: a new card in `Active` while the agent works.
5. When the card is done, click the browser.
6. Press ⌘R.
    - Viewers see: the button is now a green pill.

## 3. More screenshots

### Headline
1. Press the screenshot hotkey.
2. Drag a box around the headline.
3. Type: `Change the headline to "Coffee worth waking up for."`
4. Press ⌘↩.

### Menu cards
1. Press the screenshot hotkey.
2. Drag a box around the three menu cards.
3. Type: `Add a fourth card: Matcha Latte, "Whisked to order.", $6. Keep all four in one row.`
4. Press ⌘↩.

### Dark mode
1. Press the screenshot hotkey.
2. Drag a box around the whole page.
3. Type: `Make the whole page dark: near-black background, light text, keep the orange accent`
4. Press ⌘↩.
    - Viewers see: three cards work at the same time.
5. When all cards are done, click the browser.
6. Press ⌘R.
    - Viewers see: new headline, four cards, dark page.

## 4. Commit and push to a new branch

1. In the Hypershot header, click `main`.
2. Click `New branch…`.
    - Viewers see: the CLI panel opens with `git switch -c ` typed in.
3. Type: `demo-redesign`
4. Press Return.
5. Click `Commit All`.
    - Viewers see: the cards move to `Committed`.
6. In the header, click `Push … to demo-redesign`.
7. In the list, click `Push … commits`.
    - Viewers see: the push is done. The branch is on GitHub.
8. Open github.com/allanyu/hypershot-demo in the browser.
9. Click the branch menu. Select `demo-redesign`.
    - Viewers see: the new commits, each with a written commit message.
