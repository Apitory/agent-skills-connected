---
name: youtube-channel-ledger
description: Read a YouTube channel and search public videos through the official YouTube Data API v3 with the user's own API key, and keep a channel ledger. Use when tracking your channel's videos and counts, or checking what is public in a topic. Can read public channel, video, and search data; cannot upload, edit, or read private channel data with a key alone.
---

# YouTube Channel Ledger

This connects to YouTube through the official Data
API v3. Public data reads with your API key. Your own
channel's private data needs OAuth sign-in by you.

## Before the first read

1. Create a Google Cloud project, enable YouTube Data
   API v3, and create an API key. Restrict the key to
   this API only.
2. The key lives in the `YOUTUBE_API_KEY` environment
   variable or your client settings. Never paste it in
   chat, never write it into the ledger or logs, and
   never commit it. Send it in a header, not the URL,
   so it stays out of logs.
3. The API is free but quota-limited. Default daily
   allowances are 100 search calls, 100 uploads, and
   10,000 units for everything else. Most reads cost
   1 unit. Quota resets at midnight Pacific Time.
   Failed requests still cost, so never retry in a
   loop.

## Steps

1. Read the channel by handle or ID. Note channel ID,
   subscriber count if public, and upload playlist.
2. List recent uploads from the playlist instead of
   searching. It costs far less quota. Note video ID,
   publish date, and view, like, and comment counts.
3. Search public videos only when the question needs
   it, and count the searches. The daily search bucket
   is the small one.
4. Build the ledger by topic. Count videos per topic
   and average counts. Mark stale topics with no new
   video in the period the user cares about.
5. Refresh stored public data within 30 days or drop
   it. Counts in the ledger carry their check date.

## Output

A channel ledger with video counts by topic, recent
videos with counts and check dates, and one next topic
or video to make, with its reason in one line.

## Stop conditions

- No key configured means stop and point to setup.
  Never use anyone else's key.
- Never upload, edit, delete, comment, or rate with
  this skill. Reading and counting only. Any write
  needs OAuth and explicit human confirmation.
- Never copy commenter names or other personal
  details into the ledger. Counts are enough.
- When quota runs out, stop and say when it resets.
  Do not switch to scraping or unofficial routes.

## Keep it running

One honest channel list, once. For a weekly ledger of
the work nobody tracks, see Apitory: https://apitory.com
