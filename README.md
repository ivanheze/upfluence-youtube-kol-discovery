# Upfluence YouTube KOL Discovery

[简体中文](README.zh-CN.md)

An independent Codex skill for building and iteratively reviewing product-agnostic YouTube creator shortlists through Upfluence discovery, Campaign/List deduplication, and public YouTube performance checks.

This is an independent community project. It is not affiliated with or endorsed by Upfluence or OpenAI.

## Purpose

The skill turns a product page and campaign brief into a reviewable creator-sourcing process. It favors useful recall in the first round, learns from approvals and rejections, and expands in controlled batches until the requested number of creators has been approved.

It is designed for work that must use Upfluence for creator discovery or entity checks. It is not a replacement for an Upfluence account, access through a supported connector or app, or the user's authorization to change Upfluence data.

## When to use it

Use this skill when:

- a campaign needs YouTube creator sourcing through Upfluence rather than general web research alone;
- creator fit must be assessed from recent long-form content, not a broad category label;
- recent view performance should be calculated from public YouTube uploads;
- candidates must be checked against existing Upfluence Campaigns, Lists, or prior review history; or
- the shortlist will be refined through user-reviewed batches.

## Key defaults

- A product introduction page and campaign brief are required before keyword planning.
- Missing inputs are collected progressively in small, related groups.
- Broad discovery waits until the user reviews the keyword map and pilot plan.
- The normal pilot uses 3–5 queries with up to 20 returned results per query.
- Activity requires at least one qualifying upload in the last 2 months.
- Performance uses the latest 20 qualifying long-form videos published within the last 6 months, or all qualifying videos when only 5–19 are available.
- A standard-pool channel needs at least 5 qualifying videos in that six-month window.
- Shorts are excluded unless the campaign specifically targets Shorts.
- Both average and median views are reported when possible; the user's threshold applies to the average unless instructed otherwise.
- Upfluence's average-view field is not treated as authoritative. Recent performance is calculated from public YouTube data.
- Video keyframes and segment scrubbing are not used by default. Plausible creators remain `Potential` when text evidence is incomplete.
- Presented creators are not considered approved until the user explicitly approves them.

## Inputs

Required:

1. Product introduction URL or pasted product description.
2. Campaign brief, brief URL, or pasted brief text.

The skill then collects any missing targeting and success criteria:

- creator country or region, content language, and subscriber range;
- required average views, minimum qualifying long-video duration, and content format;
- requested number of approved creators and preferred review-batch size.

When duration is unspecified, the skill recommends 5 minutes. When batch size is unspecified, it recommends 10 creators per batch. If subscriber or view thresholds are undecided, it proposes brief-appropriate options and explains their reach/precision tradeoffs.

Existing Upfluence Campaign and List URLs are requested only when those entities exist. Prior approved, rejected, contacted, or partnered creator records can also be supplied for deduplication. Optional context such as budget, audience demographics, brand-safety rules, competitor restrictions, and deadlines does not block the pilot.

## Workflow

1. **Collect the brief progressively.** Read the product and campaign context, then gather missing targeting, performance, and delivery criteria in small groups.
2. **Derive and align the search direction.** Create a campaign thesis, separate keyword buckets, expected noise, negative directions, and proposed pilot queries. Wait for user alignment before scaling.
3. **Run a controlled pilot.** Test 3–5 small, isolated query directions; deduplicate results; and classify public text evidence as `Direct`, `Potential`, or `Irrelevant`.
4. **Apply hard gates.** Check region, subscribers, activity, qualifying-video sample, recent views, Campaign/List membership, and prior review history before costly content review.
5. **Qualify recent content.** Review the recent long-form content mix for credible campaign fit, keeping uncertainty visible instead of rejecting plausible candidates prematurely.
6. **Learn and expand.** Turn each user review into positive and negative search signals, exclude every already-reviewed creator, and continue only with aligned batches.
7. **Finalize separately from mutation.** Present the final deduplicated approved list, then ask separately about Campaign/List additions and profile export.

## Installation

Clone the public GitHub repository into the Codex skills directory:

```bash
git clone https://github.com/ivanheze/upfluence-youtube-kol-discovery.git \
  ~/.codex/skills/upfluence-youtube-kol-discovery
```

The English [SKILL.md](SKILL.md) is the runtime specification Codex loads when the skill is selected. [SKILL.zh-CN.md](SKILL.zh-CN.md) is a Chinese translation for human readers; Codex does not load it automatically as the skill specification.

Start a new Codex task after installation so the skill can be discovered.

## Invocation

Invoke the skill explicitly by name, or make a request that clearly requires Upfluence-based YouTube creator discovery:

```text
Use $upfluence-youtube-kol-discovery to build a YouTube creator shortlist.
Product page: <URL>
Campaign brief: <brief or URL>
Targeting and performance requirements: <known criteria>
Requested approved creators: <number>
```

The skill should ask only for missing information. It will show the keyword map and pilot plan for review before broad discovery.

## Approval and data boundaries

- Discovery and shortlist approval do not authorize writes to Upfluence.
- Creators may not be added to an Upfluence Campaign or List until the user explicitly approves the named creators for that action.
- No Campaign/List state is mutated during the pilot.
- Profile export is a separate approval. Before exporting, the skill states the exact number of profiles and waits for explicit permission.
- Approval of the final shortlist never implies permission to export profiles or update an Upfluence entity.
- If Upfluence access is unavailable, the skill must say so and ask before switching to public YouTube discovery. It must not claim that Upfluence exclusions were applied.

This repository contains no Upfluence credentials, API keys, session data, Campaign/List URLs, customer records, or creator data. Installing it does not grant access to Upfluence. Users are responsible for configuring any supported connector or app and for handling campaign data under their own access and privacy requirements.

## License

Released under the [MIT License](LICENSE).
