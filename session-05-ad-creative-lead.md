# Session 05, Ad Creative Lead

**Time:** 55 minutes, 1:45 to 2:40
**Pace:** ad history in 5 minutes, the run in 15, winners pattern, index and flags in 20, creative brief in 10, pick the ad to ship in 5
**Primitive:** parallel dispatch, one parent subagent fanning out to several children
**Teammate hired:** 05, Ad Creative Lead (the `performance-marketer` subagent and `/creative-brief`)
**You walk out with:** ads across one or two angles, and a creative brief a designer could act on today

---

> **During the live day.** Start a new chat for this session. If a teammate asks you to pick a scope, choose **Default**. If it offers more work, reply **park it for later**. That saves your usage for the rest of the day, and the idea is kept in `my-work/parked.md` for you to pick up at home. Type `/usage` before you start to see how much of your plan is left. Some questions come with buttons: pick the first option unless you have a reason not to.

---

## Before you start

- [ ] `CLAUDE.md` filled, with the never-list and the claim wall in Section 7
- [ ] Competitive Analyst and customer voice reports in `my-work/`
- [ ] The Content Director index from Session 04, so your ads do not duplicate your organic plan
- [ ] `brand-brain/ads/ad-copy-bank.md` filled with ads that actually ran, if you have any

---

## What this teaches

Session 04 ran one subagent. This runs a parent that can spawn several children, each working a different angle at the same time.

**Why fan out at all.** Five ad angles written one after another in a single context bleed into each other. The third angle starts sounding like the first. Five children, each with a clean context and one angle, come back genuinely different.

The second idea in this session matters more than the parallelism: **change one thing at a time.** A variant that differs from your control on one axis teaches you something when it wins. One that differs on five teaches you nothing.

---

## Steps

### 1. Give it something to learn from

Before you run anything, make sure it has your ad history. Open `brand-brain/ads/ad-copy-bank.md` and paste in what actually ran, with any performance note you have. Even "no performance data" is useful, because it stops the agent assuming.

**If you run Meta ads,** paste a screenshot of your Ads Manager into the chat, or drop in an export of your last 30 days. That gives it real spend and creative rather than your memory of it.

### 2. Run it

```
Use the performance-marketer agent to build this month's ads.
```

It sizes the run itself. Early stage or no ad history gets one angle. Everyone else gets two angles, five Meta ads and three Google headline sets each, with a creative brief per angle.

**To force specific angles:**

```
Use the performance-marketer agent with ANGLES=1,3
```

Where the five are: 1 hero product, 2 problem-solver, 3 anti-positioning, 4 social proof, 5 competitor gap.

**For everything, at home:**

```
Use the performance-marketer agent with FULL_RUN=yes
```

That is five angles dispatched in parallel. **Watch the Tasks pane** when it runs: several rows appear at once, one per angle. Click between them to watch different children working. This is the moment parallel dispatch stops being an abstraction.

### 3. Read the winners pattern first

Before the ads, open `my-work/performance-marketer/<date>-winners-pattern.md`.

It extracts the shape of your past ads: dominant format, hook style, copy length, the CTA verb you keep reaching for, phrases that recur, and the one that usually matters most, **what is conspicuously absent from the set**.

Every new ad then either matches that pattern, which is the safe test, or breaks it on exactly one axis, which is a probe. Each ad says which it is in its own "why this works" line.

### 4. Read the index, then two ads

Open `my-work/performance-marketer/<date>-index.md`. It names the strongest ad in the strongest angle, the brief ready for a designer, the ad most likely to move whatever metric you are currently weakest on, and every safety flag.

Then read **two** ads: the control, and the one probe you find most interesting. Not all ten.

### 5. Work the flags

Ad copy flags are more expensive than content flags, because a rejected ad costs a review cycle and a bad claim costs more than that.

Look especially for:

- **Invented numbers.** Anything like "loved by 10,000 customers" must trace to a real source or become a placeholder.
- **Claims past your wall.** In food, anything about digestion or immunity. In cosmetics, anything clinical.
- **Named competitors.** Fine in your internal notes, not fine in ad copy.
- **Words on your never-list.** The agent checks, but check the flag list yourself.

### 6. Turn one angle into a creative brief

```
/creative-brief
```

It asks two things, each with buttons: which campaign the brief is for, then whether its read of the angle is right. Pick the angle you want to shoot, then confirm. It mentions that ad copy is available. You do not need it today.

You get one committed visual direction: the angle in a sentence, why now with the customer theme and its count, three things the visual must contain, tone from your always and never lists, what it must not show including your category's specific visual clichés, two craft references that are deliberately not competitors, and an image prompt.

**One direction, not five.** A designer handed five options has been given none.

### 7. Turn the brief into an image

The brief ends with a finished image prompt, a negative prompt and an **Attach with the prompt** list. Open an image tool you already use, such as ChatGPT, Grok or Gemini. **Attach the files it lists first**, your pack shot and logo from `brand-brain/product-images/`, then paste the prompt. Without the attachments the tool invents a product that only looks a bit like yours.

**The thinking is in the prompt.** The tool only decides where the pixels get made, so use whichever one you already pay for. During the live session, save the prompt and move on. Generate the image at home.

### 8. Ship one ad

Take the control ad, the one that matches your winning pattern. Put it live with a small budget. The probe goes live next week, against it.

---

## Check it worked

- [ ] `my-work/performance-marketer/<date>-winners-pattern.md` exists and describes your real ads
- [ ] One or two angle folders (one if you gave it no past ads), each with `meta.md`, `google.md` and `creative-brief.md`
- [ ] An index naming the strongest ad and every flag
- [ ] One creative brief with an image prompt and a negative prompt
- [ ] The image prompt saved, ready to paste into an image tool
- [ ] Every safety flag triaged

---

## If it breaks

**It says there is no ad history.**
It will say so once and carry on from your customer themes instead. Fill `brand-brain/ads/ad-copy-bank.md` before the next run.

**The ads are good but they all sound the same.**
Angles too close together. Force distance: `ANGLES=1,3` puts hero product against anti-positioning, which cannot converge.

**The product in the image is not my product.**
You pasted the prompt without the photos. Attach your pack shot and logo, paste the prompt again and add: "use the attached product and logo exactly as they are". If `brand-brain/product-images/` is empty, add the photos there first.

**The image I generated has garbled text in it.**
Image tools are unreliable at lettering. Generate the picture with no text, then add the headline yourself in Canva or any design tool.

**Parallel run stalled halfway.**
Check the Tasks pane for which child stopped. Re-run that one angle alone with `ANGLES=`, rather than restarting the whole fan-out.

**It dropped a word my customer actually used.**
It does this when a customer's own phrasing crosses your claim wall. It flags rather than silently removing. Read the flag, then overrule it if you have the substantiation.

---

## Take-home

Compare [`examples/gur-and-ghee/my-work/performance-marketer/`](examples/gur-and-ghee/my-work/performance-marketer/) against [`examples/little-lab/my-work/performance-marketer/`](examples/little-lab/my-work/performance-marketer/) to see how differently the same method lands in a food brand and a trust-led baby category. In Gur & Ghee, read `2026-06-13-winners-pattern.md` first: both failed ads lead with a benefit word.

Read [`references/session-05-ad-creative-lead/ad-angle-templates.md`](references/session-05-ad-creative-lead/ad-angle-templates.md) and [`visual-prompt-templates.md`](references/session-05-ad-creative-lead/visual-prompt-templates.md). Then re-run in Power scope with all five angles and pick your next month's tests from the set.

**Next:** [Session 06, Marketplace Manager](session-06-marketplace-manager.md)
