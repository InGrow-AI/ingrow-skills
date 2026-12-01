---
name: run-outreach
description: Review and steer the user's InGrow outreach. Accept or reject prospects in bulk, turn the Active hours and Relationship builder add-ons on or off, schedule or remove messages, prioritize accounts and reconnect outreach accounts. Use when the user asks about their outreach queue, wants to clean up prospects, or wants to change how InGrow reaches people.
---

# Run outreach

InGrow sends connection requests and messages from the user's own LinkedIn and Gmail, inside each account's daily limits. This skill is how you check that work and steer it.

Read `how-ingrow-works` first if you have not.

## Before you start

1. Find the user's accounts and prospects with `executeSql`. Use `getDatabaseSchema` if you need the columns.
   - The user's accounts: `campaign_signal_companies` where `"profileId"` is the user's profile.
   - Their prospects: `campaign_signals` joined on `"campaignSignalCompaniesId"`.
   - Progress: `campaign_signal_events`. Messages: `campaign_signal_messages`.
2. Check the outreach accounts are connected: the active `linkedin_integration` and `gmail_integration` rows for the user. If one is disconnected, call `reconnectOutreachAccount` and give the user the sign-in link. Outreach on that channel is paused until they sign in.

## What you can do

**Review the queue.** Summarize, by account:
- who is waiting to be accepted;
- whose connection request is scheduled or sent;
- who accepted, whose messages are pending, and who replied.

Lead with what needs the user: replies, prospects waiting, and accounts with nothing happening.

**Accept prospects.** `acceptSignal` starts outreach to one prospect now. It fails when the account is not approved or not assigned, the prospect was already accepted, or no LinkedIn or Gmail account is active.

**Reject prospects in bulk.** `rejectSignals` takes up to 200 prospects, each with a short reason. Find them with `executeSql`, for example everyone at an account the user lost interest in, or everyone whose role does not match the Studio's decision-makers. Show the user the list first when it is more than a few. Outreach to them stops.

**Add-ons.** `updateProspectAddons` turns Active hours (`reachOutInActiveHours`) or Relationship builder (`relationshipBuilder`) on or off, for up to 500 prospects at a time.
- Turning one on charges its per-prospect price once for each prospect it was off for. Read the current price in https://tryingrow.com/llms-full.txt and tell the user the total first.
- Active hours suits senior people who rarely log in.
- Relationship builder suits people who post often.

**Messages.**
- `scheduleCampaignMessage` adds a follow-up for a prospect who has not replied.
- `deleteScheduledCampaignMessage` removes one.
- Replies to someone who wrote back never go through the queue. Draft them, and send with `sendLinkedinMessage` or `sendEmail` only after the user approves the exact text.

**Priority.** `prioritizeCompany` moves an account with a fresh why-now to the front of the queue. Unprioritize it when the moment has passed.

## Output

Keep it short. One line per account that needs attention, with the next step. Finish with the one action you recommend, and what it costs if it costs anything.

## Guardrails

- Bulk actions get shown to the user before they run.
- Nothing is sent as the user without their approval of the exact text.
- Stay inside the user's own accounts and prospects unless they are an admin and ask about the team.
