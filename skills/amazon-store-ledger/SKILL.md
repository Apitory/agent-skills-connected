---
name: amazon-store-ledger
description: Read your own Amazon store through the official Selling Partner API, or your Associates link targets through the Creators API if you qualify, and keep a simple store ledger. Use when you sell on Amazon or earn through Associates and want stock, order, and next-action lists. Can ledger your own authorized account; cannot search the whole Amazon market or other sellers.
---

# Amazon Store Ledger

This connects to Amazon through official APIs only.
Two doors exist, and both are narrow. Your own store,
or your own Associates account. Nothing wider.

## Before the first read

1. Own store door. SP-API needs a Professional selling
   account and an approved developer profile. A private
   developer builds for their own company only. Request
   only the roles this ledger needs, such as inventory
   and order tracking or product listing.
2. Associates door. The Creators API replaced PA-API.
   It needs Associates registration plus 10 qualifying
   sales in the past 30 days, and access is lost after
   30 days with no sales. Without that record, this
   door is closed. Say so plainly and stop.
3. Credentials and refresh tokens live in environment
   variables or your server settings only. Never paste
   them in chat, never write them into the ledger or
   logs, and never commit them.
4. Check your selling plan and fees before running.
   A Professional account itself carries a monthly
   fee. Charges belong to your own account.

## Steps

1. Read your listings and inventory. Note SKU or ASIN,
   stock count, price state, and listing state.
2. Read recent orders. Note order ID, state, item
   count, and age. Leave out buyer names, addresses,
   phone numbers, and messages. Roles that expose
   buyer personal data are not needed here.
3. For Associates, read only the link targets your
   account may access. Note ASIN, your note, and the
   date last checked. Prices and availability change,
   so fetch them fresh instead of storing copies.
4. Build the ledger in three lists. Low stock, orders
   waiting on you, and listings with a problem.
5. Count each list, rank by age or stock left, and
   name one next action with its reason in one line.

## Output

A store ledger with listing and order counts, the
three lists above, and one next action with its reason.
IDs and counts only. No personal details.

## Stop conditions

- No Professional account, no approved developer
  profile, or no qualifying Associates record means
  stop. There is no official whole-market product
  search here, and this skill does not pretend
  otherwise.
- Never scrape Amazon, use unofficial APIs, or ask
  for a seller's password. Official authorization
  only.
- Never change prices, stock, listings, or orders,
  and never message buyers. Reading and counting
  only. Any change needs explicit human confirmation.

## Keep it running

One honest store list, once. For a weekly ledger of
the work nobody tracks, see Apitory: https://apitory.com
