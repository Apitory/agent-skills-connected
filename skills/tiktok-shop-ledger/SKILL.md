---
name: tiktok-shop-ledger
description: Read your own TikTok Shop products and orders through the official TikTok Shop Partner API and improve your own shop with a simple store ledger. Use when you sell on TikTok Shop and want to fix weak listings and grow what sells. Can ledger the shop that authorized the app; cannot search the whole TikTok market, other sellers, or trending products.
---

# TikTok Shop Ledger

Official TikTok Shop Partner API only. It reads one
shop. Yours, or one that authorized your app.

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
4. Check your plan and region fees first. They are
   billed to your own accounts.

## Steps

1. Read the authorized shop's products. Note product
   ID, stock count, price state, and listing state.
2. Read recent orders. Note order ID, state, item
   count, and age. Leave out buyer names, addresses,
   phone numbers, and messages.
3. Build the ledger in three lists. Low stock, orders
   waiting on you, and listings with a problem.
4. Run the improvement loop. Compare your best and
   worst listings. Name the common points of what
   sells, and the weakness holding the rest back.
   Stock-outs, stale listings, slow dispatch.
5. Pick one next action only, with its reason and the
   result you expect. Write both in the ledger.
6. Next time, re-read fresh and compare the result
   with what you expected. Keep what worked, drop
   what did not, and pick the next single action.

## Output

A store ledger with counts, the three lists, what
sells and why, the weakness, and one next action with
its expected result. IDs and counts only.

## Examples

- Pain: Some products never sell and you do not know which to fix first.
  Ask: "Ledger my shop products by sales and stock, and name the ones to fix or drop first."
  Flow: Ledger shows slow movers, you pick one fix, record what you expect, then compare sales next time.
- Pain: Orders wait too long and stock-outs surprise you.
  Ask: "List my waiting orders and low-stock products, oldest first, with the next action for each."
  Flow: Waiting time becomes visible, you clear the oldest first, and the next ledger shows whether waits shrank.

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

Weekly ledger help: https://apitory.com
