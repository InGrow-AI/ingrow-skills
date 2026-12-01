---
name: find-and-qualify-accounts
description: Find companies that fit the user's Studio, check why each one is worth reaching now, and add the good ones to the InGrow pipeline with a why-now and an account health score. Use when the user wants new accounts, a list of companies, or to add specific domains to outreach.
---

# Find and qualify accounts

A list of lookalike companies is not a pipeline. This skill only adds companies that fit the Studio and have a reason to talk now, and it hands InGrow that reason so the outreach opens with it.

Read `how-ingrow-works` first if you have not.

## Before you start

1. Call `getStudio` and read it fully. If the ideal customer profile or the account health instructions are missing, help the user write them first and save them with `updateProduct`.
2. Ask the user anything the Studio does not answer:
   - how many companies they want;
   - which signal to source from, for example funding, hiring, a competitor's customers, or their own list.
3. Call `listSignalCategories` and pick the category that matches the reason for reaching out.

## Steps

1. **Source candidates.** Use the data tools that fit the signal. Each call costs money; prices are in https://tryingrow.com/llms-full.txt. Examples:
   - recent rounds: `secSearchFormD`;
   - hiring: `linkedinSearchJobs`;
   - a competitor's audience: `linkedinGetCompanyPosts`, then `linkedinGetPostReactions`.

   Check `campaign_signal_companies` and `linkedin_company_events` with `executeSql` first, so you don't pay for what InGrow already has.
2. **Hard filters.** Send the domains to `checkIcpHardFilters`. It removes companies outside the Studio's size and locations, companies already in the CRM, and companies already in the queue. Drop the ones it removes.
3. **Industry fit.** For each remaining company, compare what it does with the Studio's ideal customer and its "who not to target". Drop anything that does not fit, and say why in one line.
4. **Why now.** For each company, write one or two sentences with the concrete, dated trigger, for example "Raised a $12M Series A on 3 Nov and posted 4 SDR roles since". If you cannot find a real trigger, say so rather than invent one.
5. **Account health.** Score each company from 0 to 100 against the Studio's account health instructions, counting only signals you actually found. If the Studio has no instructions, leave the score out and let InGrow score it.
6. **Show the user.** Show the list: company, why now, score, and anything you dropped and why. Ask before adding.
7. **Add them.** Call `processIcpDomains` with up to 50 domains per call. For each domain pass:
   - `whyNow`;
   - `accountHealth` (if you scored it);
   - `categoryId`;
   - any `prospectLinkedinUrls` you already know.

   Use `skipHardFiltersAndDirectlyFindProspects` only when the user explicitly wants these exact companies added regardless of the Studio.
8. **Report back.** When the "ICP run evaluation" arrives, tell the user how many companies and prospects were added, and which ones dropped out and why.

## Output

A short table of the added companies (domain, why now, account health), then the funnel counts. Offer to prioritize the strongest one or two with `prioritizeCompany`.

## Guardrails

- Never add companies the user did not see, unless they set up a routine that does this on its own.
- A score under 30 means the company will not be added. Do not inflate a score to get one in.
- Keep each why-now factual and dated. It becomes the first line of the outreach.
