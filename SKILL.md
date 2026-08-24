---
name: upfluence-youtube-kol-discovery
description: Build and iteratively review product-agnostic YouTube KOL shortlists using Upfluence discovery, campaign/list deduplication, and public YouTube performance checks. Use when a campaign brief requires creator sourcing through Upfluence rather than general web-only research.
---

# Upfluence YouTube KOL Discovery

Use Upfluence to discover YouTube creators for any product campaign. Optimize the first round for useful recall, learn from the user's approvals and rejections, and expand in reviewed batches until the requested number of approved candidates is reached.

## Non-negotiable defaults

- Require both a product introduction page and a campaign brief before keyword planning. The product is known; the brief determines the campaign angle.
- Collect missing inputs progressively. Ask one small group of related questions at a time instead of presenting a long form.
- Do not begin broad creator search until the user has reviewed the keyword map and a small pilot plan.
- Do not export creator profiles during discovery or intermediate review. After the final list is confirmed, state the exact number proposed for export and ask whether to export it.
- Do not add creators to an Upfluence Campaign or List until the user explicitly approves the named creators for that action.
- Do not inspect video keyframes or scrub through video segments by default. Use titles, descriptions, chapters, transcripts when available, and channel content patterns. Retain plausible candidates as `Potential` when text evidence is incomplete.
- Treat Upfluence's average-view field as non-authoritative for this workflow. Calculate recent YouTube performance from public long-form video data.

## Stage 1: collect the brief progressively

First request the required campaign context if it is not already present:

1. Product introduction URL.
2. Campaign brief or brief URL.

If either page cannot be accessed, ask the user to paste the relevant product description or brief text. Do not infer missing campaign direction from the product category alone.

After reading both, ask for missing targeting and success criteria in this order, omitting anything already supplied:

1. Targeting group: creator country/region, content language, and subscriber range.
2. Performance group: required average views, minimum qualifying long-video duration, and required content format. If the user does not know the duration, recommend 5 minutes and ask for confirmation.
3. Delivery group: requested number of approved creators and preferred review-batch size; recommend 10 per batch when unspecified.

If the user does not know a subscriber or average-view threshold, propose a small set of brief-appropriate options with their reach/precision tradeoffs and ask the user to choose. Do not block keyword brainstorming while waiting for an arbitrary threshold.

Use these performance defaults unless the brief explicitly overrides them:

- Activity: at least one qualifying upload in the last 2 months.
- View window: the latest 20 qualifying videos published within the last 6 months.
- Minimum sample: at least 5 qualifying videos in that six-month window. Fewer than 5 means the channel is too inactive for the standard pool.
- Exclude Shorts unless the campaign explicitly targets Shorts.
- Report both average and median views when possible, but apply the user's stated threshold to the average unless instructed otherwise.

A `qualifying video` means every public channel upload that meets the agreed platform format, duration, and date rules, regardless of whether its topic is campaign-relevant. Use the most recent qualifying uploads chronologically; never cherry-pick relevant or high-performing videos for the performance calculation.

The activity, minimum-sample, and view-window rules measure channel activity and performance only. They do not require the creator to have published target-product or campaign-relevant content within the last 6 months or 2 months. Evaluate product and campaign relevance separately; absence of relevant content inside these time windows is not by itself a rejection reason.

Then ask about existing Upfluence entities only if they exist:

- Upfluence Campaign URL.
- Upfluence List URL.

Do not require either URL for a new project. Extract internal IDs from supplied URLs without asking the user to provide IDs. Also ask for any previously approved, rejected, contacted, or partnered creator list when one exists.

Optional inputs should not block the pilot: reference creators, anti-references, budget, audience demographics, competitor restrictions, brand-safety rules, contact-data requirements, deadline, and geographic audience requirements distinct from creator location.

## Stage 2: derive and align the search direction

Translate the product page and brief into a short campaign thesis:

- The product and category.
- The consumer job or recurring task it addresses.
- The reason to buy rather than use the current alternative.
- The desired creator capability and video format.
- The content directions that look adjacent but would produce the wrong audience or execution.

Brainstorm an Upfluence-specific keyword map:

1. Core product nouns and category names.
2. Adjacent products with similar buyers, use cases, price level, retail context, or decision complexity.
3. Competitor and incumbent brand names when allowed.
4. Broader creator categories as separate exploratory buckets, not mixed blindly with product terms.
5. Negative content directions for manual exclusion.

For each bucket, explain why it may find suitable creators and its likely noise. Upfluence keywords may match account metadata, historical content, a single placement, or weak semantic associations. Do not assume a quoted phrase or `[product] review` behaves as an exact content-title search.

Show the keyword map and proposed pilot queries to the user. Wait for alignment before scaling.

## Stage 3: run a controlled pilot

Keep platform, region, language, subscriber range, activity, Campaign exclusion, and List exclusion fixed. Change only the keyword bucket being tested.

- Run 3–5 small queries, normally capped at 20 results each.
- Keep product-noun, adjacent-product, brand, and broad-category queries separate so their yield is measurable.
- When using multiple keywords in one Upfluence query, explicitly note that matching may behave like OR.
- Report a result count as `returned up to the query limit`; never claim it is the total addressable pool when the tool does not provide a total.
- Deduplicate by Upfluence influencer ID and YouTube channel ID.

Classify the pilot sample using public text evidence:

- `Direct`: recurring content about the target or strongly analogous products.
- `Potential`: a credible product-review or technical capability, but limited or incomplete category evidence.
- `Irrelevant`: a clearly wrong primary direction, semantic false positive, inactive long-form channel, or unsuitable format.

Present the pilot with:

- Query and returned count.
- Direct/Potential/Irrelevant counts.
- Main false-positive patterns.
- A small initial KOL shortlist with channel links, metrics, recommendation reasons, search direction, and uncertainty.
- A recommendation to retain, revise, split, or drop each keyword bucket.

Do not export or mutate Campaign/List state during the pilot.

## Stage 4: apply hard gates before expensive review

For candidates from approved keyword buckets, verify as early as practical:

- Creator country/region.
- YouTube subscriber range.
- Activity within 2 months.
- At least 5 qualifying long videos in the last 6 months.
- Average views across the latest 20 qualifying videos in that window, or all qualifying videos when there are 5–19.
- Absence from supplied Campaign and List URLs.
- Absence from previously reviewed or rejected candidates unless the user explicitly asks to reconsider them.

Use Upfluence for creator identity, region, subscriber data, and entity deduplication. Use public YouTube data for the view calculation. Batch identity and Campaign checks where possible. If List membership is interface-only, use the least costly reliable method and explain any interface limitation rather than silently skipping the check.

Use the available Upfluence connector or app for discovery and entity checks. If Upfluence access is unavailable, report the missing capability and ask whether to continue with public YouTube discovery; do not imply that Upfluence exclusions were applied. Avoid interactive-browser bulk work when a connector can perform the same operation.

## Stage 5: first-round content qualification

Review the recent long-form content mix, normally the latest 20 qualifying titles, and label major themes. Judge whether the creator can plausibly execute the brief rather than relying on a generic Home, Tech, Lifestyle, or other category label.

Consider:

- Recurring target or analogous product coverage.
- Evidence of reviews, comparisons, setup, testing, long-term use, purchase guidance, or technical explanation in text metadata.
- Whether the product's consumer logic matches the campaign angle.
- Whether another topic dominates the channel so strongly that the campaign would feel anomalous.
- Original creator-led content versus obvious faceless affiliate compilations or corporate channels, when the brief requires an individual KOL.

Do not require textual proof of teardown or measurement for a first-round candidate. Preserve reasonable possibilities as `Potential` and state what remains unverified. Reject only clear mismatches or hard-gate failures.

## Stage 6: learn from review and expand in batches

After every user review:

1. Summarize why creators were approved or rejected.
2. Convert the feedback into positive and negative search signals.
3. Update keyword buckets and content rules without overfitting to a single creator.
4. Exclude every already reviewed creator from later batches.
5. Search the next approved batch only after alignment.

Continue in batches until the requested number of approved creators is reached. Distinguish `presented`, `approved`, and `remaining needed`; do not treat a delivered candidate as an approved result.

## Candidate output

For every presented creator include:

- Creator and clickable YouTube channel URL.
- Upfluence influencer ID when available.
- Creator region and verification source.
- Subscribers.
- Qualifying-video sample size and date window.
- Average and median long-form views.
- Relevant recent content examples.
- Search keyword/bucket that found the creator.
- Recommendation reason tied to the brief.
- Risk or uncertainty.
- Campaign/List deduplication status.

Separate `Priority` and `Potential` candidates. Keep rejected or duplicate creators in an internal audit list with reasons so they do not reappear.

## Finalization and export

When the requested number has been approved, present the final deduplicated list and stop. Then ask separately whether the user wants:

1. The approved creators added to an Upfluence Campaign or List.
2. Profile export.

Before any export, state the exact number of profiles that would be exported and wait for explicit approval. Never infer export permission from approval of the shortlist.
