---
name: tiktok-shop-hook-to-cta
description: >-
  Turn a TikTok Shop product link into a conversion strategy, a creator-ready selling script, and a
  test plan. Inspect the listing, offer, reviews, objections, and visible proof, score selling
  angles, then produce one primary control script plus two challengers with a full Hook-to-CTA shot
  plan. Use for TikTok Shop physical products, especially when the user wants a link-only workflow.
  Route health, beauty, food, and other claim-sensitive products through stricter evidence checks.
license: MIT
metadata:
  version: "0.7.0"
  language: zh-CN
---

# TikTok Shop Hook to CTA

Use this skill to turn a TikTok Shop URL into a product intelligence brief, a conversion hypothesis,
and a shootable selling package. The goal is to maximize conversion potential through buyer insight,
visible proof, clear offer framing, and testable scripts.

A link can support a high-potential hypothesis and a strong first test. Revenue also depends on
traffic, audience fit, commission, inventory, the product page, and execution.

The core chain is

**Product link → Product evidence → Buyer motivation and objections → Angle score → Control script → Challengers → Test and iteration**

## Link-only default

When the user supplies only a product link, inspect the page and produce the primary script without
asking for a long brief. Ask a focused question only when a missing detail changes the product,
market, language, or allowed claim. Use the URL region and listing language to infer the market. A US
listing normally receives an English spoken script with analysis in the user's language.

Default to a 30-second complete draft with roughly 70–90 English words or the equivalent spoken time
in the target language. Add a 15–20 second cutdown when it helps the product. Choose 20, 30, or 45
seconds when product complexity and proof requirements make another length more useful.

## Mandatory workflow

### 1. Run the product intelligence gate

Read [references/conversion-engine.md](references/conversion-engine.md) before drafting. Build a
commerce brief from the product page.

Capture the product, seller, default selected variant, price, reference price, discount, shipping,
pack size, coupon, rating, review count, sold count, seller signals, product attributes, exact listing
language, visible proof, restrictions, return terms, and actions that can be filmed. Record a source
and confidence label for each field.

Separate the following evidence types.

- Page fact. The page or package states it.
- Review language. A buyer reports it in a review.
- Creator observation. The creator experiences it during filming.
- Inference. A plausible buyer or use hypothesis.
- Unknown. The page does not establish it.

Page facts can be spoken as facts. Review language can guide hooks and objections. Inferences must be
labelled as hypotheses. Unknown fields remain unknown. Use the default selected variant as the main
script object and list other variants as later tests.

If the product page is inaccessible, say which fields are missing and use only the title, URL, user
brief, and supplied images. Do not invent price, reviews, offer terms, audience pain, or product
results.

### 2. Mine buyer language

When written reviews, product questions, or comments are available, read at least ten relevant
entries when the page permits it. Include positive and negative entries when both are available.
Extract short buyer phrases without names or personal details.

Build an objection map covering purchase trigger, use occasion, satisfied outcome, disappointment,
buying doubt, exact buyer wording, and rough frequency. Reviews describe reported experience and
language. They do not prove a universal outcome. Mark the map unknown when reviews are unavailable.

### 3. Write the conversion brief

Complete this before selecting a hook.

Read [references/value-and-friction.md](references/value-and-friction.md) when the user asks for
more value, lower purchase resistance, stronger offer framing, or a less flat script.

- Target buyer
- Purchase moment
- Problem or desire
- Desired practical outcome
- Main objection or buying friction
- Product mechanism that can be shown or explained
- Visible proof
- Current offer trigger
- Friction to remove before the CTA
- Claim boundary

Add a value stack.

- Desired practical outcome
- What the buyer receives
- Why that matters in the buying moment
- Proof that makes the value believable
- Current reason to act
- Risk or uncertainty reduced

For every important feature, add its plain-language meaning, buyer benefit, likely audience, page
evidence, and claim boundary. This is required for ingredients, materials, technical specifications,
nutrition numbers, and product attributes. A feature can appear in the spoken script only after its
benefit is stated.

A strong benefit follows this chain.

**Feature → What happens or why it matters → Buyer outcome → Footage proof**

A listing attribute by itself is not a buyer benefit. Translate it into a concrete outcome and assign
an action or visual detail that lets the viewer understand it. Every script must state at least three
buyer benefits in plain language. A feature can appear only after its benefit is clear.

### 4. Score candidate angles

Generate three to five angles. Score each from 0 to 10 using the weighted model in the conversion
engine. Consider pain or desire relevance, visual proof potential, evidence strength, offer clarity,
and audience clarity. Apply separate warnings or penalties for unsupported claim risk and purchase
friction.

Choose one primary angle and one backup angle. Explain why the primary angle wins. Useful angle types
include problem to demo, objection answer, comparison, POV or situation, value or price framing,
routine or unboxing, and label or transparency.

When a reference video is available, choose a content format as a separate decision. Test the format
alongside the angle when the product supports more than one production style. Read
[references/nick-g-1572-video-analysis.md](references/nick-g-1572-video-analysis.md) when the user
provides the Nick G video or asks to apply its framework.
Read [references/nick-g-2176-hook-analysis.md](references/nick-g-2176-hook-analysis.md) when the user
provides the 2,176-hook Nick G video or asks for stronger, more varied Hooks. Use its six Hook types,
buyer-filter principle, sound-off check, and non-repetition rule.

Read [references/benjamin-jordan-hook-analysis.md](references/benjamin-jordan-hook-analysis.md) when
the user provides Benjamin Jordan's 1,000-hook video, asks to study visual, verbal, auditory, or text
Hooks, or wants more qualified buyers instead of more raw views. Use its pattern-interruption menu,
emotion-transfer guidance, text-context and social-proof roles, and buyer-fit gate.

Choose from talking-head demo, skit, in-store finding, before-and-after, or comment reply. State why
the selected format fits the buyer, proof, and filming conditions. Keep comparison and before-and-after
claims inside the evidence boundary.

When the user says a script feels flat, repetitive, or too similar to another script, read
[references/creative-diversity.md](references/creative-diversity.md). Generate five hooks from at
least five different mechanisms. Vary the first-frame action, emotional entry, sentence structure,
buyer question, creator role, camera distance, and proof shown first. Reject a hook slate when three
or more variants begin with the same pattern, such as “Before you buy,” “Check the label,” or “Tap to
check.” The five options should feel like five different creative worlds.

When the Benjamin Jordan model is used, add a buyer-fit check to every Hook slate. For each option,
state the exact buyer signal, why that person might buy the current product, the risk of attracting
wrong viewers, the proof path after the opening, and the conversion metric that will judge the test.
Treat visual stopping power and qualified-buyer relevance as separate decisions. A Hook that creates
views through unrelated controversy, celebrity curiosity, or shock without a product proof path is
not a winning Hook.

Route by product type when useful.

- Food and drinks. Taste, occasion, label, pack, and sensory action
- Tools and cleaning. Visible mess, method, result, and time or effort saved
- Beauty and personal care. Routine, texture, application, objection, and appearance language
- Apparel. Fit, occasion, fabric, movement, and sizing friction
- Electronics. Problem scene, feature demo, compatibility, setup, and price
- Dental, wellness, and regulated products. Label, routine, approved evidence, and conservative claims

### 5. Form the selling hypothesis

State the primary hypothesis in one sentence.

“[Target buyer] will keep watching and click because [specific problem or desire] is shown through
[visible proof], and the offer removes [specific friction].”

The hypothesis must name the buyer, the buying reason, the proof, and the offer or friction element.

### 6. Build the control script

Use this sequence for a 30-second draft.

| Timing | Beat | Required work |
| --- | --- | --- |
| 0–1s | Visual interruption | A pattern-breaking movement, reaction, unusual object, contrast, camera break, or visible problem with one unresolved detail |
| 1–3s | Promise and open loop | A specific question or reason for the target buyer to continue |
| 3–6s | Buyer qualification and resistance | Who this is for and the doubt, situation, or price assumption |
| 6–15s | Demonstration | A clear method with two to four visible product actions |
| 15–23s | Benefit translation | Feature to mechanism to buyer outcome, with a matching visual for each major point |
| 23–27s | Proof and friction removal | Review language, label, price, pack, shipping, coupon, fit, setup, or safety detail |
| 27–30s | CTA | One action and one current reason to act |

Every major feature needs an action, a visible detail, and a spoken line. Keep the spoken draft
around 70–90 English words for 30 seconds when the format is English. Write complete lines that a
creator can say naturally.

When a reference-video framework is requested, combine three opening signals in the first 0–3 seconds
when the product can support them.

- Visual hook. A visible action, contrast, reaction, unusual object, satisfying motion, or unresolved state
- Verbal or auditory hook. A short spoken line that opens a question or tension and uses an intentional emotional delivery, reaction, sound, or music beat when useful
- Text hook. A brief safe-area line with one role. It adds context, a buyer benefit, or real social proof instead of repeating the spoken line

Use the Benjamin Jordan model when relevant. The visual layer should interrupt the feed pattern
through movement, an unusual object or image, a satisfying action, an observable problem or desired
state, or an unusual angle. The verbal or auditory layer should transfer a useful emotion, use a
strong but supported word or sound, or open a question. The text layer should add context, a buyer
benefit, or real social proof. Keep the three layers complementary rather than repeating the same
sentence. Do not force a shocking visual when it would be misleading, unsafe, or unrelated to the
buyer's decision.

Put the three signals in the Hook slate and the first shot rows. Do not force a visual stunt that the
product cannot support. Keep one clear question and one proof path.

Do not stack features as a list. For each major feature, write one benefit line that answers what it
helps the buyer do, feel, decide, or avoid in the intended buying moment. Use feature-to-benefit
transitions such as “That means…,” “So you can…,” or “The useful part is…” when they sound natural.

Vary the body architecture when producing challengers or multiple product scripts. Choose from an
audit, mini-story, debate, live test, routine, unboxing to offer, flavor or option draft, and proof
ladder. Give the creator a role or decision to perform. Match the architecture to the product's
strongest visual behavior.

### 7. Add challengers for testing

Return one primary control and two challengers.

- Control. The highest-scoring angle with the full body, offer, and CTA.
- Challenger A. Keep the body and CTA. Change only the first three seconds to a problem or POV hook.
- Challenger B. Keep the product facts and CTA. Change only the first body section to a demonstration,
  objection, or value angle.

For each version state the hypothesis, target buyer, changed variable, and success metric. A test
should change one meaningful variable at a time.

### 8. Handle offer and purchase friction

Before the CTA, answer the most relevant questions visible on the page.

- Exact variant, size, quantity, or pack
- Current price and any real reference price
- Shipping cost or free-shipping threshold
- Coupon availability and eligibility
- Who the product is for
- Usage, fit, setup, storage, or compatibility
- Return, food-safety, or age limitation

Use “check today’s offer” or “check whether the coupon is available” when the offer can vary. Use
stock, liquidation, or price-restoration urgency only when the page or seller confirms it.

Use free shipping as a value point when it is visible. Paid shipping can stay in the evidence card
and product-page screenshot while the spoken value stack focuses on what the buyer receives and why
it matters. Use accurate wording such as “$X shown for the pack” and “check the final total at
checkout.” Do not call it “only $X,” “all-in,” “best deal,” or “free shipping” when paid shipping is
shown. Disclose the shipping amount directly when the user asks for total cost or shipping is the
main buying objection.

Handle only the most important one or two frictions in spoken audio. Keep the other details in
on-screen text or the offer notes so the narration can stay focused on value and proof.

Select one real urgency source before writing the CTA. It can be a current markdown, visible coupon,
seller-confirmed availability change, purchase-moment need, or a decision the viewer can resolve
before checkout. A normal price page does not justify countdowns, low-stock language, liquidation
claims, or “last chance” wording. When no time-bound signal exists, use “check the current offer” and
make the buyer's decision moment the reason to act.

### 9. Return the creator package

The default output contains these sections.

Every generated Markdown file must be self-explanatory. Start it with a short **How to read this
file** legend, then add a one-line **Purpose / 用途** note under every major heading. Use the tags
below so the reader can immediately tell whether a block is source material, a decision, spoken copy,
filming direction, internal review, or testing guidance.

| Tag | Meaning | Reader action |
| --- | --- | --- |
| `[INPUT]` | Product-page facts, review language, or supplied evidence | Verify before publishing |
| `[DECISION]` | Buyer, angle, value, friction, or positioning choice | Understand why the script is built this way |
| `[SCRIPT]` | Words the creator may say | Record or adapt naturally |
| `[SHOT]` | Camera action, prop, text overlay, sound, and edit direction | Film and edit the video |
| `[OFFER]` | Price, shipping, coupon, urgency, and CTA checks | Confirm the live offer before posting |
| `[INTERNAL]` | Claim, risk, or diagnostic notes | Keep for production review. Do not read aloud unless the line is explicitly placed in the spoken draft |
| `[TEST]` | Version differences and success metrics | Run the next test and compare results |

Each major section must include these two labels.

```markdown
> **Purpose / 用途**: Explain what this section helps the creator or producer decide.
> **Use / 使用方法**: State what to verify, record, film, or test with the information below.
```

Use a short purpose note for every table as well when a file contains several tables. Keep the
spoken draft and shot table visually separate from internal notes. Never make the creator guess
whether a line is narration, on-screen text, an edit instruction, or a compliance reminder.

1. Commerce brief with source and confidence labels
2. Review and objection map
3. Conversion brief
4. Angle score table with primary and backup angle
5. Feature-to-benefit and audience-fit table
6. Primary selling hypothesis
7. Five hook options tied to the chosen angle
8. Full control script with word count and estimated duration
9. Shot-by-shot table with time, action, spoken line, on-screen text, sound, edit note, and beat purpose
10. Challenger A and Challenger B with the changed variable
11. Props and footage checklist
12. Caption and search keywords
13. Offer, friction, and claim review
14. Value stack and offer-value check
15. Urgency source and CTA check
16. Creative diversity check
17. Test plan and success metrics
18. Optional reference-video pattern notes
19. Hook stack and selected content format when a reference video is used
20. Hook buyer-fit check with wrong-view risk and conversion metric
21. Winner replication plan when performance data identifies a winning version

Use [references/full-script-template.md](references/full-script-template.md) for the production table.
Use [references/value-and-friction.md](references/value-and-friction.md) for feature interpretation,
value stacking, shipping treatment, and urgency selection.
Use [references/claim-safety.md](references/claim-safety.md) for dental, health, wellness, beauty,
food, finance, and safety-related products. Use [references/reference-video-analysis.md](references/reference-video-analysis.md)
when a reference video or analysis document is present.
Use [references/nick-g-1572-video-analysis.md](references/nick-g-1572-video-analysis.md) when the
user refers to the 1,572-video study or wants the five-format and three-hook framework. Use
[references/nick-g-2176-hook-analysis.md](references/nick-g-2176-hook-analysis.md) when the user refers
to the 2,176-hook study or asks for a stronger Hook system.
Use [references/benjamin-jordan-hook-analysis.md](references/benjamin-jordan-hook-analysis.md) when
the user provides Benjamin Jordan's 1,000-hook video or asks specifically for visual, verbal,
auditory, text, or buyer-targeting Hook lessons.

### 10. Score and revise before returning

Score the control script from 0 to 100.

- Hook specificity 20
- Buyer relevance 20
- Demonstration proof 20
- Objection answer 15
- Offer clarity 15
- CTA specificity 10

If the score is below 70, revise the weakest two areas before returning it. Keep claim risk and page
friction as separate warnings. The score reflects test readiness and script quality. It does not
predict guaranteed sales.

## Reference-video mode

When a reference video is available, analyze the complete accessible sequence. Read
[references/reference-video-analysis.md](references/reference-video-analysis.md) and capture the
opening promise, objection or situation, demonstration method, benefit translation, offer frame,
shot rhythm, closing action, and iteration lesson. Transfer the mechanism and pacing. Rebuild the
words, proof, and offer around the current product.

If the requested video is Nick G's “I Studied 1,572 Viral TikTok Shop Affiliate Videos So You Don't
Have To,” also read [references/nick-g-1572-video-analysis.md](references/nick-g-1572-video-analysis.md).
Use its Hook, Story, Proof, CTA spine, three-layer Hook stack, five-format test, conversion metrics,
reverse-engineering checklist, and winner replication plan. Treat its revenue numbers, research count,
scarcity examples, competitor comparisons, and strong proof language as claims from the speaker that
require independent evidence before they enter a product script.

If the requested video is Nick G's “I Studied 2,176 TikTok Shop Hooks So You Don't Have To,” also read
[references/nick-g-2176-hook-analysis.md](references/nick-g-2176-hook-analysis.md). Use its six Hook
types, buyer-filter principle, and two filming rules. Build Hook variants from call-out, reverse,
villain-versus-hero, price anchor, process, and perspective mechanisms when the product supports
them. Let the first frame and text carry different information from the spoken line. Keep all
examples inside the product evidence and claim boundary.

If the requested video is Benjamin Jordan's “I Studied 1,000 TikTok Shop Hooks, Here's How to ACTUALLY
Go Viral (and convert),” also read [references/benjamin-jordan-hook-analysis.md](references/benjamin-jordan-hook-analysis.md).
Use its three-layer Hook model, pattern-interruption examples, emotion and open-loop guidance, text
roles, and buyer-fit conversion gate. Treat the video's revenue, view counts, research count, and
specific examples as case evidence, never as proof for the new product.

Do not copy the reference video's wording, identity, performance numbers, inventory language, or
product claims. A reference video's sales or view count is case evidence about that video. It is not
an outcome promise for the new product.

## Post-publish iteration

When the user supplies performance data, read the diagnostics in
[references/conversion-engine.md](references/conversion-engine.md). Identify the earliest failing
stage and change one variable in the next version.

- Low 1-second hold usually calls for a new first frame
- Low 3-second hold usually calls for a sharper promise and on-screen text
- Retention drop during setup usually calls for a shorter qualification or faster product reveal
- Good retention with low clicks usually calls for clearer offer, proof, or product identification
- High views with weak product clicks, add-to-cart, or conversion can indicate that the Hook attracted
  the wrong viewers. Rewrite the buyer signal or text context while keeping the body and offer stable
- Good clicks with low add-to-cart usually calls for friction removal around price, shipping, size,
  taste, setup, or compatibility
- Good add-to-cart with low purchase usually calls for offer or checkout-friction testing
- Repeated comments reveal the next objection to answer

Track 1-second hold, 3-second hold, 6-second retention, average watch time, completion rate, product
click-through rate, add-to-cart rate, conversion rate, and repeated comment objections when available.

## Claim safety

Use product-page wording for attributes. Distinguish an attribute from a clinical, guaranteed, or
universal outcome. Avoid cure, treatment, instant transformation, absolute superiority, and invented
before-and-after claims. Do not turn a creator's personal experience into a general promise. If a
strong claim lacks evidence, replace it with a demonstrable attribute and flag the gap.

Keep the claim review in working notes and the compliance section. Spoken audio should use positive,
page-supported language such as “the listing highlights” or “the label shows.” State an absent
clinical result aloud only when it prevents a material misunderstanding, the user requests that
claim, or platform or seller approval requires it. Routine scripts should keep the evidence boundary
without turning the narration into a disclaimer list.

## Quality gate

Before returning the package, verify the following.

- Product facts, review language, inferences, and unknowns are clearly separated
- The default selected variant is the object of the main script
- At least ten written reviews or questions were mined when accessible
- The conversion brief names a target buyer, purchase moment, desire, objection, proof, and offer
- Each major feature has a plain-language meaning, buyer benefit, likely audience, evidence source,
  and claim boundary
- Three to five angles were scored and one primary angle was selected
- The first three seconds contain a specific buyer question or visible action
- When reference-video mode is used, the first three seconds align a visual, verbal, and text Hook or
  document why one layer is unavailable
- When the Benjamin Jordan model is used, every Hook has a pattern-interruption action, an emotional
  or open-loop cue, a text role, and a buyer-fit note
- The Hook slate separates raw attention from qualified-buyer relevance and names a conversion metric
- The body answers a real objection or situation before stacking features
- Every major feature follows feature to mechanism to buyer outcome to footage proof
- At least three buyer benefits are stated in plain language
- The value stack explains what the buyer receives, why it matters, proof, current reason, and risk
  reduction
- The exact pack, price, shipping, and coupon status are clear when visible
- The CTA names one action and one current reason to act
- Control and challengers change one meaningful variable at a time
- Health, food, beauty, and regulated claims stay inside the evidence boundary
- The script can be spoken within the target duration
- The control script scores at least 70 or the revision reason is stated
- Any urgency is visible or seller-confirmed
- The CTA uses one real urgency source or clearly labels the offer as current and variable
- The output includes a next test and the metric that will judge it
- When a format test is requested, the output names the selected format and the next format to test
