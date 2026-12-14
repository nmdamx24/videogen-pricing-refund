# Videogen Review: What a Video Actually Costs, Which of the Three Plans Fits You, and the Refund Fine Print to Read Before You Subscribe (Full Pricing Breakdown Inside)

VideoGen's three paid plans cost $29, $59 or $149 per user per month (or $19, $39 and $99 billed yearly), and one minute of Standard-quality generated video burns 1,200 credits, which works out to roughly $12 at the top-up rate. The product itself is genuinely capable, but the fine print around credits and refunds is where most of the recent complaints live. This review walks through the current pricing after the October 2026 plan restructure, the real cost per video, where the generation quality holds up and where it doesn't, and the billing rules you should know before entering a card number.

A quick note on where these numbers come from: VideoGen overhauled its plans on October 1, 2026, replacing the old Pro/Business structure with Pro, Advanced and Ultra. Some older reviews still quote the previous prices, so anything you see citing $12 or $74 per month is outdated.

## Quick answer: which plan should most people buy?

> **Start with Pro at $29/month (or $19/month billed yearly).** It includes 6,000 credits, enough for about 4 minutes of generated video or 37 minutes of still-image video each month, plus API and MCP access on every paid plan. Pay monthly, leave the cancel option open, and turn off automatic top-ups before you generate anything. Yearly billing saves money, but all purchases are non-refundable, so monthly is the safer first move.

👉 **[Check VideoGen's current Pro, Advanced and Ultra prices](https://videogen.io/pricing?fp_ref=cash)**

## Full plan comparison (November 2026)

| Plan | Monthly | Billed yearly | Credits/month | Included | Get it |
| --- | --- | --- | --- | --- | --- |
| Pro | $29/user/mo | $19/user/mo | 6,000 (~4 min generative video) | 15 GB storage, Standard models, API + MCP | **[Open Pro on the pricing page](https://videogen.io/pricing?fp_ref=cash)** |
| Advanced | $59/user/mo | $39/user/mo | 18,000 (~12 min generative video) | 100 GB storage, Max quality models | **[Compare Advanced pricing](https://videogen.io/pricing?fp_ref=cash)** |
| Ultra | $149/user/mo | $99/user/mo | 60,000 (~41 min generative video) | 2 TB storage, Max quality models | **[See Ultra plan details](https://videogen.io/pricing?fp_ref=cash)** |

The minute estimates are the vendor's, based on one-minute videos at Standard quality, and they're alternative uses of the same balance. The official rate card prices AI avatar video at 10 credits per second, so 6,000 credits also covers about 10 minutes of avatar video, or roughly 37 minutes of still-image video at 20 credits per second for generative versus cheaper image-based clips.

There's no free plan on the pricing page. The homepage invites you to make your first video free, but the help center states that exporting video requires a paid plan, and the site doesn't state the export resolution or watermark rules for that trial video. Treat it as a test drive, not a usable output.

## What one video actually costs you

This is the part most reviews skip, and it changes the value math considerably.

The official rate card charges:

- **20 credits per second** of AI-generated video at Standard quality
- **10 credits per second** for AI avatar video
- **5 credits per AI image**
- **100 credits per workflow run**
- Exports up to 1080p are free

So the raw clips for one minute of Standard-quality generated video use 1,200 credits. At the top-up rate of $1 per 100 credits, that's about **$12 per minute** before you've spent anything on images or workflow runs. High quality costs five times as much per second, meaning a single minute of High quality video would consume an entire month of Pro credits. If your plan is to produce polished generative footage regularly, Pro alone won't carry it.

Still-image and avatar video are the value plays. 37 minutes of still-image video per month on Pro is a lot of explainer content, and that's where the plan pricing makes sense.

Two billing rules matter more than the sticker price:

1. **Plan credits reset every month and don't roll over.** A quiet month is money gone. Credits you buy separately ($1 per 100) never expire and do roll over.
2. **Automatic top-ups may be on by default.** Check that setting before you generate, or a heavy session quietly turns into extra charges.

Rates also move. VideoGen raised motion graphics from 30 to 100 credits in October 2026, and its API page still says "starting at $16" while the pricing page says $19, so confirm the live price at checkout. For teams planning commercial production through the API, The Rundown listed a $360/month add-on in August 2026, though that's a single unverified source, so ask before you build on it.

## Who fits VideoGen, and who should look elsewhere

**Good fit:**

- **Content marketers turning scripts or blog posts into narrated explainers.** Still-image video is cheap per minute, so Pro goes a long way.
- **Course creators with existing slide decks.** Slides-to-video with AI narration saves recording time.
- **Developers and teams building automated video pipelines.** API, MCP, TypeScript and Python SDKs are included on every paid plan, and it connects to ChatGPT, Claude, Zapier, Make, Slack, Cursor, plus Premiere Pro (where you can generate and import as an editable sequence). This is the standout feature; one reviewer scored it 9/10.

**Skip it or look elsewhere if:**

- You need a fixed avatar presenter for training videos. HeyGen or Synthesia do that job better.
- You want lots of High quality generative footage on a budget. The credit burn makes that expensive.
- Your team bills per seat. Three Advanced seats billed yearly run over $117 per month combined.

## What the product actually does well

VideoGen (the company is VideoGen, Inc., founded 2022, San Francisco, Y Combinator-backed) lets you start a video six ways: from a script, a voiceover, a slide deck, a storyboard, an existing video you want restyled, or a blank editor, with AI agents set up as creative director, editor and copywriter. One editor covers all three output types, still-image, avatar and fully generated video, against a shared credit balance.

On models, the platform runs its own VideoGen Model 1 (launched October 20, 2026, generating multi-shot videos up to ten minutes with sound, currently in a limited partner release with invisible AI watermarks) alongside third-party models including Runway, Kling and Firefly, so you don't need separate accounts. Other useful pieces: 200+ AI voices with one-click translation and localization, animated captions, pause and filler-word trimming, reusable brand assets (actors, products, locations, props you can reference with @ in prompts), team workspaces, and collaborative editing added in version 4.4. VideoGen says over 5 million creators and teams use it, though that's the vendor's own figure.

The official page doesn't state how many avatars you get, so if avatars are your main use case, check the library before committing.

## How good is the generated video, honestly?

An independent tester on dev.to ran repeated tests in May 2026, re-generating the same prompts multiple times and checking frames for drift. The results split cleanly:

- **Reliable:** broad action intent, subject-background coherence, medium-length motion arcs. Early drafts are usually usable.
- **Shaky:** gesture detail and object placement that requires precise contact.
- **Weak:** readable text inside the video, hand anatomy (fingers fusing or floating), and locked framing across longer clips. The tester also documented a recurring "anchoring drift" where a character slides or subtly rescales over several seconds as the background changes.

The same tester's prompt tips are worth using: put the subject and action in the opening sentence, keep aesthetic modifiers under two, state camera behavior explicitly, and never ask for exact text or a perfect hand shape. Plan to treat your first output as a proposal and budget an edit pass.

Cybernews, reviewing earlier in 2026, reached a similar verdict from a different angle: the tool is built for speed and scale on repetitive formats like explainers and social clips, not cinematic storytelling, with heavy stock-footage reliance making some outputs feel generic and limited control over precise scene timing.

## The billing risk, in numbers

Trustpilot showed VideoGen at a 2.7 TrustScore ("Poor") from 108 reviews as of November 16, 2026, and the company had not replied to negative reviews. The score deserves a closer read than the headline number.

The profile's overall split looks healthy at 55% five-star and 35% one-star, but only 12 reviews landed in the last 12 months. The average is largely carried by older positive reviews. Among the 20 most recent one-star reviews, about 12 describe billing, cancellation or refund problems (charges after cancelling, refused same-day refunds), about 9 describe support failures (chatbot loops, unanswered emails), about 7 mention product bugs, and about 3 couldn't account for where their credits went. Recent complaints from June and July 2026 fit the same pattern.

Now layer on the terms of service: **all purchases are non-refundable, and cancellation takes effect at the end of the paid term.** Capterra shows 1.2/5, though from only five reviews, so read it as a thin signal rather than a definitive one.

The practical protection is boring but real: subscribe monthly, keep your cancel date in your calendar, switch off automatic top-ups on day one, and avoid annual billing until you've run at least two full billing cycles. Annual Pro saves $120 per year versus monthly, but you'd be prepaying a non-refundable $228 to a company whose recent reviews describe refused refunds.

## How it compares with the alternatives

| Tool | Third-party score | Price | Free plan | Best for |
| --- | --- | --- | --- | --- |
| VideoGen | 6.6/10 | From $29/mo | No | Marketers making explainer, avatar and social videos at volume |
| InVideo | 6.8/10 | From $20/mo | Yes | Creators editing their own footage with AI shots |
| Fliki | 7.3/10 | From $28/mo | Yes | Script-to-narrated-video workflows, 300 voices in 80+ languages |
| HeyGen | 8.0/10 | From $29/mo | Yes (3 watermarked videos/mo) | Avatar-led presenter and translation videos, 175+ languages |

Those exit routes are real, not just talking points. InVideo's terms allow refunds on unused plans within 7 days, which VideoGen's terms don't. Fliki's free plan lets you test the workflow indefinitely before paying. HeyGen is the safer pick if avatars are your core need rather than one feature among six. Scores above are SaaSPic's, checked November 2026.

## FAQ

**Can I get a refund from VideoGen?**
No. The terms state all purchases are non-refundable, and cancellation takes effect at the end of the paid term. Recent Trustpilot reviews describe refund requests being refused even same-day, and the company hasn't replied to negative reviews on Trustpilot.

**Is there a free plan?**
No. There's a free first video as a trial, but the help center says exporting video requires a paid plan, and the site doesn't publish export resolution or watermark terms for that trial video.

**What is VideoGen Model 1?**
VideoGen's first in-house generation model, released October 20, 2026. It produces multi-shot videos up to ten minutes with sound from a single prompt, planning story, dialogue, shots and pacing itself. It's in a limited partner release with invisible AI watermarks, and VideoGen opened a $1 million free credits program alongside it.

**Is yearly billing worth it?**
It's cheaper per month ($19 vs $29 on Pro, a $120 annual saving), but prepaying a non-refundable annual term is a bad first move given the billing complaints. Try monthly first.

## The decision, in one pass

- **Still-image or script-based explainers, one person:** Pro at $29/month covers it, and the credits stretch to 37 minutes of that style of video.
- **More than 4 minutes of generated video per month, or you need top-quality models:** Advanced is the floor, since Pro only includes Standard models.
- **Team training at avatar scale (roughly an hour of avatar video monthly):** Ultra, or honestly, look at HeyGen first.
- **Developers building pipelines:** every paid plan includes API and MCP, which few competitors offer at this tier, though confirm current API pricing at checkout given the $16/$19 mismatch between pages.

Before you pay: turn off automatic top-ups, note your billing date, and assume every credit spent is gone at month's end. If that trade sounds fair for the output quality you saw in the free first video, VideoGen at Pro on monthly billing is a reasonable bet.

👉 **[Start with VideoGen Pro on monthly billing and test it on your own scripts](https://videogen.io/pricing?fp_ref=cash)**
