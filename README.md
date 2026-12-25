![PeekPick: Swap what you have for what you need. No money. Barter marketplace.](assets/cover.png)

PeekPick is a swipe-to-swap barter marketplace I co-founded where people trade items directly with no money involved.

Live app: https://peek-pick-final.vercel.app

## The problem

Most resale marketplaces turn unwanted items into cash transactions, pricing negotiation, and shipping hassles. People who just want to trade something they no longer use for something they need end up scrolling past listings built for buyers and sellers.

## What I designed

I moved the interface to a swipe-first card stack with a warm blush canvas (`#FFEAE0`), deep cocoa ink (`#3A1A1A`), and emerald (`#047857`) for the primary want-to-trade action. Dark mode uses a warm cocoa palette so both themes read as the same app. Guest visitors can browse seeded items immediately before signing up to swap or chat.

[ASK RAIN: Who are your PeekPick co-founders/teammates and what role did each person hold?]

## What I built

The app lives in `peek-pick-swap-main/`. The frontend uses Vite, React 18, TypeScript, Tailwind CSS, and shadcn/ui. The backend uses Express 5, SQLite (`better-sqlite3`), JWT authentication, `bcryptjs`, `multer` uploads, and `web-push` notifications. The seed script creates 8 demo users in Iloilo with verified accounts and sample items.

## One decision and why

Every text color and scrim on the blush canvas and user photos was measured for WCAG contrast before shipping. The original muted reference tint (`#A07570`) measured 3.43:1 on blush, so it was darkened to `#7A4E48` (6.0:1) for readable body text. The emerald action color was set to `#047857` (5.5:1 on white) because brighter greens fail text contrast on filled buttons.

[ASK RAIN: Is there a product decision on PeekPick, such as leaving cash completely out or adding Super Swaps, that you want to explain in your own words?]

## How to run it

```sh
cd peek-pick-swap-main
npm install
npm run seed      # create demo users and items once
npm run server    # start the API on http://localhost:3001
npm run dev       # start the frontend on http://localhost:8080
```

Demo login: `ella@peekpick.demo` / `demo1234`. Signup verification codes print to the server console.

Run tests with:

```sh
npm run test:server   # backend end-to-end check
npm test              # frontend unit tests
```
