---
name: tiktok-shop-ledger
description: Read your own TikTok Shop products and orders through the official TikTok Shop Partner API and keep a simple store ledger. Use when you sell on TikTok Shop and want stock, order, and next-action lists in one place. Can ledger the shop that authorized the app; cannot search the whole TikTok market, other sellers, or trending products.
---

# TikTok Shop Ledger

This connects to TikTok Shop through the official
Partner API. It reads one shop only. The shop you own,
or a shop that authorized your app.

## Before the first read

1. You need a TikTok Shop seller account and a Partner
   Center developer registration. App developers submit
   company information and a business certificate. US
   and UK partners also pass a compliance and legal
   review, which TikTok says can take three weeks or
   more. Start there, not with code.
2. Create the app in Partner Center and enable only the
   scopes this ledger needs. Product and order reading
   is enough. Extra scopes slow review and approval.
3. The shop authorizes the app. Tokens come from that
   authorization. Keep the app secret and tokens in
   environment variables or your server settings only.
   Never paste them in chat, never write them into the
   ledger or logs, and never commit them.
4. Check what your plan and region charge before
   running. Fees belong to your own accounts.

## Steps

1. Read the authorized shop's products. Note product
   ID, stock count, price state, and listing state.
2. Read recent orders. Note order ID, state, item
   count, and age. Leave out buyer names, addresses,
   phone numbers, and messages.
3. Build the ledger in three lists. Low stock, orders
   waiting on you, and listings with a problem.
4. Count each list and rank by age or stock left.
   The next action is the oldest waiting order or the
   emptiest listing, with the reason in one line.
5. Re-read fresh next time and update the check date.
   Compare counts, not copied customer details.

## Output

A store ledger with product and order counts, the
three lists above, and one next action with its reason.
IDs and counts only. No personal details.

## Stop conditions

- No authorized shop means stop. There is no official
  way to search the whole market, other sellers, or
  trending products with this API, and this skill does
  not pretend otherwise.
- Never scrape TikTok, use unofficial APIs, or ask for
  a seller's password. Official authorization only.
- Never change prices, stock, listings, or orders, and
  never message buyers. Reading and counting only.
  Any change needs explicit human confirmation.
- If a token expires or authorization is revoked, stop
  and report it. Re-authorization is the shop owner's
  step, not something to work around.

## Keep it running

One honest store list, once. For a weekly ledger of
the work nobody tracks, see Apitory: https://apitory.com
