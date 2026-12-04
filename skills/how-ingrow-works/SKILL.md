---
name: how-ingrow-works
description: How InGrow works inside, read before any other InGrow task. Covers the Studio, account health, how companies and prospects move through the pipeline, outreach and its add-ons, the data APIs, and where to find live prices and rate limits. Use whenever the user asks what InGrow can do, what something costs, why a company or prospect is where it is, or before running any InGrow workflow.
---

# How InGrow works

InGrow is the GTM layer for AI agents. It gives you live data on companies and people (LinkedIn, X, Glassdoor, job boards, website traffic, tech stacks, SEC filings and more), finds and scores the accounts that fit the user, finds the right people at them, and runs outreach from the user's own LinkedIn and email.

Everything runs through one API key, for the MCP server and the REST API alike, and draws from one balance in dollars.

## Live prices, rate limits and routes

Never guess a price or a limit. Read https://tryingrow.com/llms-full.txt. It is generated from the same source the API bills from, and it lists:

- every API: route, request body, price per call and rate limit;
- the monthly price of each LinkedIn and email outreach account;
- the per-prospect price of each outreach add-on;
- the free credit, the cost headers and the error codes.

Human-readable docs with a playground for every API are at https://tryingrow.com/docs.

How billing works:
- Every successful call is charged from the organization's balance and logged. Failed calls are refunded.
- Each response carries `x-cost-usd` and `x-balance-usd`.
- `402` means the balance is too low, or the member hit the monthly spend limit an admin set for them in Team.
- `429` means the per-second rate limit for that source was hit; wait for `retry-after` seconds and try again.
- Every charge shows in the dashboard under Developer → Usage: API calls, outreach add-ons and the monthly account charges.

## The Studio

The Studio is the organization's single source of truth for who is a good fit. It is one markdown document. Read it with `getStudio` before judging any company or person, and never assume what it says. Change it with `updateProduct`: read it first, then send the full updated document.

A complete Studio has these sections:
- what the company sells;
- the pains it solves and the benefits;
- the ideal customer profile: industries, company sizes, locations;
- the decision-makers to reach;
- who not to target;
- competitors and reference clients;
- the outreach voice;
- the meeting link;
- the account health instructions.

**Account health instructions** say which signals make an account worth working now for this business, for example a recent funding round, hiring for the team the user sells to, a new leader in that team, web traffic growth, or a competitor's customer. They also say what a win looks like. InGrow scores every account against them from 0 to 100. When they are missing, it falls back to a general formula. Help the user write them: list the signals that fit their market and ask what a win is. Do not invent customers or numbers.

## The company flow

Companies live in `campaign_signal_companies`, one row per company per organization.

1. **Sourcing.** You find candidate companies with the data APIs, from the user's own list, or from a signal such as a funding round or a hiring spree.
2. **Hard filters.** `checkIcpHardFilters` checks each domain against the Studio's company size and locations, the user's CRM, and the outreach queue. Only domains that pass go on.
3. **Industry fit.** You check each company against the Studio yourself before adding it. `processIcpDomains` does not check industry for you.
4. **Adding.** `processIcpDomains` takes up to 50 domains per call and works in the background. For each domain you can pass:
   - `whyNow`: the concrete trigger that brought the company up. It is saved on every prospect added from that company and used in their messages.
   - `accountHealth`: a 0 to 100 score you worked out from the Studio's instructions. When set, InGrow uses it instead of scoring the company itself.
   - `categoryId`: the signal category, from `listSignalCategories`.
   - `prospectLinkedinUrls`: people you already know at the company.
   - `findMoreProspects`: whether to search for more people there.

   When the run finishes you get an "ICP run evaluation" with the funnel and a cursor for looking up what was added.
5. **Scoring.** Companies scoring under 30 are saved as `not-passed`. The others become `approved`, with `accountHealth`, `industryScore` and a `breakdown`.
6. **Assignment.** Each approved company is assigned to one team member (`profileId`) who has an active LinkedIn or Gmail account. That member's accounts send the outreach.
7. **Priority.** `prioritizeCompany` moves an account to the front of the queue. Use it when the why-now is fresh and strong.

Company `status` is one of:
- `approved`: being worked;
- `pending`: waiting for the user's approval in the app;
- `rejected`: the user said no;
- `not-passed`: filtered out by fit or health.

## The prospect flow

Prospects are people at the user's accounts. They live in `campaign_signals`, linked to the company by `campaignSignalCompaniesId` and to the person by `linkedinProfileId`. Each prospect has:
- a fit score (`confidenceScore`);
- a `whyNow`;
- a category;
- the matched role and the reasoning, in `metadata`.

1. **Found.** InGrow finds the right roles at each approved company, checks each person still works there, and adds them with status `message_scheduled`. Poor fits come in as `rejected`, with a `negativeReason`.
2. **Accepted.** Outreach to a prospect starts when it is accepted: a `signal_accepted` event, plus default messages written from the Studio, the prospect and the why-now.
   - `acceptSignal` starts one right away.
   - Otherwise InGrow works an account one prospect at a time, best fit first, and starts the next when nobody at that account was accepted in the last 3 days.
3. **Connection.** If the prospect is not a connection yet, InGrow schedules the connection request inside the account's daily limit.
4. **Messages.** Messages and follow-ups are stored in `campaign_signal_messages`:
   - status `pending` means scheduled;
   - `sent` means delivered;
   - `paused` means on hold.

   They go out on the planned days, within each account's sending limits. Use `scheduleCampaignMessage` and `deleteScheduledCampaignMessage` to add or remove one.
5. **Reply.** Everything stops for a prospect who replies. The conversation continues in the user's inbox, never in the queue.
6. **Rejection.** `rejectSignals` rejects one or many prospects at once, each with a reason. Outreach to them stops.

Every step is logged in `campaign_signal_events`, with the event name, the channel and `eventAt`:
- `signal_accepted`
- `connection_scheduled`
- `connection_sent`
- `connection_accepted`
- `linkedin_profile_view`
- `linkedin_post_liked`
- `message_scheduled`
- `message_sent`
- `reply_received`
- `meeting_booked`

## Outreach accounts and add-ons

Outreach is sent from the user's own accounts, never used to scrape data:
- LinkedIn: connection requests and messages.
- Email: from their Gmail.

Each connected account has a monthly price, charged from the balance while the account is active. If one disconnects, `reconnectOutreachAccount` returns a sign-in link for the user.

Two add-ons are off for every prospect by default. Turn them on or off for many prospects at once with `updateProspectAddons`.
- **Active hours** (`reachOutInActiveHours`): the connection request waits until the person has been active on LinkedIn in the last 3 days, and InGrow keeps checking their activity. When it is off, the request goes out without waiting.
- **Relationship builder** (`relationshipBuilder`): InGrow likes the person's latest post after the connection request goes out.

Turning an add-on on charges its per-prospect price once for each prospect it was off for. Turning it off is free and does not refund. Always tell the user the total before turning one on for many prospects.

## Data APIs

Every data API is also an MCP tool, for example `linkedinGetProfile`, `linkedinGetCompanyPosts`, `twitterSearch`, `glassdoorGetCompanyReviews`, `webTrafficGetWebsiteTraffic`, `secSearchFormD` and `tregGetEmail`, `tregFindPhone`, `blitzSearchCompanies`, `blitzSearchPeople`. The full list, with bodies and prices, is in llms-full.txt. Prefer data InGrow already saved before paying for a live call:
- `linkedin_company_events` holds each company's latest funding, news, articles and web traffic;
- `executeSql` reads the organization's own tables;
- `getDatabaseSchema` shows the columns.

## Ground rules

- Read the Studio before judging fit. Never fabricate names, numbers, posts or dates.
- Show the user what a bulk action will do and cost before you run it: adding many companies, rejecting many prospects, turning on add-ons.
- Messages and comments as the user (`sendLinkedinMessage`, `sendEmail`, `postLinkedinComment`) go out only after the user approves the exact text.
- Scope every query to the user's organization.
