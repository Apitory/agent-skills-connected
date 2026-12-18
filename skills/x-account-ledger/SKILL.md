---
name: x-account-ledger
description: Read your own X account posts and counts through the official X API on pay-per-use credits and keep an account ledger. Use when tracking what you posted and how it performed, with the cost counted first. Can ledger the account that owns the developer app at the owned-reads rate; cannot read for free, and cannot like, follow, or quote through the self-serve API.
---

# X Account Ledger

This connects to X through the official X API. There
is no free tier. You buy credits up front and every
read draws them down, so count the cost before reading.

## Before the first read

1. Create a developer app in the X Developer Console
   with the same account you want to ledger. Owned
   reads, the cheap rate, apply only when the app
   owner reads their own account.
2. Tokens live in environment variables or your server
   settings only. Never paste them in chat, never
   write them into the ledger or logs, and never
   commit them.
3. Know the prices before running, as of 2026-12-18.
   Owned reads cost $0.001 per item. Reading other
   posts costs $0.005 each, profiles $0.010 each.
   Creating a post costs $0.015, or $0.200 with a URL.
   Prices change, so check the official pricing page
   and set spend warnings in the console first.
4. Agree a read budget with the user in items and
   dollars. Reading 1,000 of your own posts is about
   $1 at the owned rate. Reading strangers is not.

## Steps

1. Read your own posts through the owned-reads route.
   Note post ID, date, and public counts. Private
   metrics only where X returns them to you.
2. Read mentions only if the user asks, within the
   agreed budget. Note counts and age, not people.
3. Build the ledger by topic. Count posts per topic
   and average the returned counts.
4. Mark stale topics and posts still waiting on a
   reply the user owes.
5. Report what the run cost in items read, next to
   the ledger. No silent spend.

## Output

An account ledger with post counts by topic, recent
posts with counts and check dates, the items read and
their cost, and one next post to make with its reason.

## Stop conditions

- No credits, no app, or no agreed budget means stop.
  Never scrape X, use unofficial APIs, or ask for the
  account password.
- Never post, reply, DM, like, follow, or quote with
  this skill. Likes, follows, and quotes are not even
  available on the self-serve API. Reading only. Any
  write needs explicit human confirmation and its
  price stated first.
- Never copy follower lists or other people's
  personal details into the ledger. Counts are enough.
- When the budget is spent, stop. Do not top up or
  widen the read without the user saying so.

## Keep it running

One honest account list, once. For a weekly ledger of
the work nobody tracks, see Apitory: https://apitory.com
