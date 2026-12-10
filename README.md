# Spending dashboard

Hi, welcome! This is my personal spending dashboard. It turns the statement downloads from
my credit cards into one page that shows where the money went.

**[▶ Try the live demo](https://mannben.github.io/spending/demo.html)**. It's the same page
filled with made-up numbers, and it needs no password.

The real dashboard is at [mannben.github.io/spending](https://mannben.github.io/spending/).
It's password-locked, so it only opens for me.

![The dashboard filled with made-up example data](demo.png)

*Every number above is invented. The cards, amounts, and months come from sample files.*

## What it shows

- **The headline:** how much was spent over the period, and on how many cards.
- **Each card:** spending per card.
- **Spending by month:** one bar per month, newest first. A dashed line marks a usual
  month, and months over it are flagged. Click a month to see its categories.
- **Spending by category:** a donut of the biggest categories, with a button that opens
  every category month by month.

## How the real page stays private

- **Encrypted before upload.** `index.html` is locked with AES-256-GCM, using a key derived
  from the password with PBKDF2-SHA256 (600,000 rounds). Without the password, the file
  holds only scrambled bytes.
- **Opened in the browser.** The password is checked on your own device with the browser's
  built-in WebCrypto. Nothing is sent anywhere.
- **Summaries only.** Even unlocked, the page holds totals and each category's three most
  frequent merchants, never a single transaction or a bank's full description.
- **Statements stay home.** The bank files never leave my laptop. This repo only ever
  holds the files listed below.

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | The real dashboard, encrypted |
| `demo.html` | The same page with made-up numbers |
| `demo.png` | The screenshot above |
| `README.md` | This page |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

The page is built and uploaded by a small Python tool that reads Chase, Amex, and Wells
Fargo CSV downloads. That code lives in a separate private repo.
