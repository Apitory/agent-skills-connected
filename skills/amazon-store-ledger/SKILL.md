---
name: amazon-store-ledger
description: Read your own Amazon store through the official Selling Partner API, or your Associates link targets through the Creators API if you qualify, and improve your own store with a simple store ledger. Use when you sell on Amazon or earn through Associates and want to fix weak listings and grow what sells. Can ledger your own authorized account; cannot search the whole Amazon market or other sellers.
---

# Amazon Store Ledger

Official Amazon APIs only. Two narrow doors. Your
own store, or your own Associates account.

## Before the first read

1. Own store door. SP-API needs a Professional selling
   account and an approved developer profile. Request
   only the roles this ledger needs.
2. Associates door. The Creators API replaced PA-API.
   It needs Associates registration plus 10 qualifying
   sales in the past 30 days, and access is lost after
   30 days with no sales. Without that record, this
   door is closed. Say so plainly and stop.
3. Credentials and refresh tokens live in environment
   variables or your server settings only. Never paste
   them in chat, never write them into the ledger or
   logs, and never commit them.
4. Check your plan and fees first. A Professional
   account carries a monthly fee, billed to you.

## Steps

1. Read your listings and inventory. Note SKU or ASIN,
   stock count, price state, and listing state.
2. Read recent orders. Note order ID, state, item
   count, and age. Leave out buyer names, addresses,
   phone numbers, and messages. Roles that expose
   buyer personal data are not needed here.
3. For Associates, read only your link targets. Note
   ASIN, your note, and check date. Fetch prices fresh
   instead of storing copies.
4. Build the ledger in three lists. Low stock, orders
   waiting on you, and listings with a problem.
5. Run the improvement loop. Compare your best and
   worst listings. Name the common points of what
   sells, and the weakness holding the rest back.
6. Pick one next action only, with its reason and the
   result you expect. Write both in the ledger. Next
   time, compare the result with the expectation,
   keep what worked, and pick the next single action.

## Output

A store ledger with counts, the three lists, what
sells and why, the weakness, and one next action with
its expected result. IDs and counts only.

## Examples

- Pain: Stock-outs and bad reviews reach you after the damage.
  Ask: "Ledger my products by stock and rating, and flag low stock and new low ratings first."
  Flow: Early flags rise to the top, you restock or fix one listing, then compare rating and stock next time.
- Pain: Listing problems hide among products that sell fine.
  Ask: "Check my listings for missing information and weak points, ranked by how much they may cost sales."
  Flow: Problems are ranked, you fix the top one, record the change, and compare the product next time.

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

Weekly ledger help: https://apitory.com
