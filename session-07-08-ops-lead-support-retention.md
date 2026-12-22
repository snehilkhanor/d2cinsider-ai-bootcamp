# Sessions 07 and 08, Ops Lead and Support and Retention Manager

**Time:** 60 minutes, 3:50 to 4:50
**Pace:** Ops Lead in 20 minutes, Support and Retention Manager in 25, support playbook in 10, choose your one moment to ship in 5
**Primitive:** triggers, when X happens do Y
**Teammates hired:** 07 Ops Lead (`/ops-manager`), 08 Support and Retention Manager (`/retention-manager`)
**You walk out with:** SOPs with triggers precise enough to actually fire, a vendor template, WhatsApp and email flows, two customer segments, and a support playbook

---

> **During the live day.** Start a new chat for this session. If a teammate asks you to pick a scope, choose **Default**. If it offers more work, reply **park it for later**. That saves your usage for the rest of the day, and the idea is kept in `my-work/parked.md` for you to pick up at home. Type `/usage` before you start to see how much of your plan is left. Some questions come with buttons: pick the first option unless you have a reason not to.

---

## Before you start

- [ ] `CLAUDE.md` filled, including the anti-positioning in Section 3
- [ ] Customer voice report in `my-work/`
- [ ] Any returns and repeat-purchase numbers you have, pasted into `brand-brain/`

---

## What this teaches

Both teammates in this session produce documents whose whole value is a **precisely defined trigger**.

"Stockout" is not a trigger. "Inventory below 20 units on a product that sold more than 50 last month" is a trigger, because somebody can tell you whether it has fired.

That is the discipline. An SOP with a vague trigger never runs. A retention message with a vague trigger sends to the wrong person at the wrong moment, which is worse than not sending.

The second idea is the section everybody skips: **when not to send.** A win-back landing on a customer with an open complaint does more damage than sending nothing at all.

---

## Steps

### 1. Write the operations down

```
/ops-manager
```

It picks the two SOPs your data says you need most, plus the one vendor template most likely to save you time this month, and **it tells you which two it picked and why before writing**, so you can redirect in one line.

The five it chooses from:

| SOP | Pays off when |
|---|---|
| Stockout response | A top product runs out and everyone scrambles |
| Returns spike | Returns on one product jump in a week |
| Freelancer onboarding | You brief every new hire from scratch |
| New product launch | The eighteen things between deciding and going live |
| Press or influencer inquiry | Separating real opportunities from time-wasters |

### 2. Check the triggers can actually fire

Open each SOP and read the `Trigger:` line at the top. Ask yourself one question: **could someone who is not me tell whether this has fired today?**

If no, rewrite it until yes. That is a two minute edit and it is the difference between a document and a system.

### 3. Read the escalation point

Every SOP names the moment you stop following it and call the founder. In food and cosmetics, anything involving an allergen, foreign matter or a customer reporting illness escalates immediately, before the rest of the playbook runs.

**Check that line matches your category.** It is written from your `CLAUDE.md` compliance section, so if it looks thin, your compliance section is thin.

### 4. Build the retention flows

```
/retention-manager
```

It writes the five moments where customers quietly slip away:

| Moment | Fires | Channel |
|---|---|---|
| Order confirmation | On payment | Email for the record, WhatsApp for the warmth |
| Delivery check-in | 3 days after delivery | WhatsApp |
| Replenishment | Consumption window minus 7 days | WhatsApp |
| Win-back | 60 days quiet, from a repeat buyer | Both |
| First to second purchase | 21 days after a first order | Email |

Plus two segments defined as **runnable filters**, not descriptions. "Two or more orders in the last 180 days, most recent within 60 days" is a segment. "Loyal customers" is not.

### 5. Read the WhatsApp templates out loud

Genuinely, out loud.

WhatsApp arrives in the same thread as messages from someone's family. It either sounds like you or it should not send. Email can be a brand. WhatsApp cannot.

If a line makes you wince, change it in the file. That file is what gets loaded into your WhatsApp Business platform.

### 6. Check the compliance section on every template

Stricter here than anywhere else in the bootcamp, because the downside is an account ban rather than an awkward sentence.

- **Marketing templates need opt-in and platform approval.** Utility templates, like an order confirmation with no offer in it, are treated differently. Each template says which it is.
- **Every marketing message needs a way to stop receiving them.**
- **Email needs an unsubscribe link.** Not optional under India's DPDP Act.
- **No invented offers.** If a discount appears that you did not authorise, it will eventually become a discount you have to honour.

### 7. Notice what your anti-positioning rules out

If your `CLAUDE.md` says you never compete on price, then the standard win-back discount and the standard subscribe-and-save are both unavailable to you.

That is a harder brief and the correct one. Read how the win-back works without an offer. It is usually more honest than the discount version, and it is the clearest example today of `CLAUDE.md` shaping output three sessions downstream.

### 8. Write the support playbook

Your retention flows cover the messages you send. This covers the ones you receive.

```
Using my latest customer voice report and the retention templates you just wrote, write my-work/retention-manager/support-playbook.md. Include the eight questions and complaints customers raise most, with a count for each from my data, and an approved reply for each in my brand voice. Then add when to refund, when to replace and when to escalate to me, following the compliance rules in CLAUDE.md. Flag any reply where you had to guess my policy.
```

**Read the flags first.** Every guessed policy is a decision you have been making case by case. Write the real answer into `CLAUDE.md` so it is made once.

### 9. Ship one moment

Choose **one** template now. Tonight or tomorrow, load it into your WhatsApp Business platform and set its trigger. Watch it for two weeks.

All five at once and you will never know which one worked.

---

## Check it worked

- [ ] `my-work/ops-manager/sops/` has two SOPs, each with a trigger someone else could evaluate
- [ ] `my-work/ops-manager/vendor-kit/` has a vendor template with placeholders, not invented names
- [ ] `my-work/retention-manager/whatsapp/` and `/email/` have templates
- [ ] Every template has a filled "when not to send" section
- [ ] `my-work/retention-manager/segments/` has two segments written as filters
- [ ] One retention moment is live, with the date you switched it on

---

## If it breaks

**The SOPs are for problems I do not have.**
Tell it what is actually happening: "I am hiring a freelancer next month and fielding press. Write those two instead."

**A segment has no size in it.**
It will not estimate customer counts it cannot see. Connect the store, or paste the numbers and ask it to fill them.

**The replenishment timing looks wrong.**
It derives that from your data, and if it only has one data point it says so. Check the flag. Run it against one cohort before rolling it out to everybody.

**A template feels pushy.**
Say which line and why. Most of these skills carry a rule against upselling, so a pushy line usually means it inherited something from your own past copy.
- [ ] `my-work/retention-manager/support-playbook.md` exists, and you settled at least one flagged policy

---

## What good looks like

[`examples/gur-and-ghee/my-work/ops-manager/`](examples/gur-and-ghee/my-work/ops-manager/) and [`retention-manager/`](examples/gur-and-ghee/my-work/retention-manager/), which includes a finished `support-playbook.md` and a win-back message written for a brand that never discounts. Little Lab's [`retention-manager/`](examples/little-lab/my-work/retention-manager/) is worth a look too: eleven files, and a different set of moments because a baby skincare buyer replenishes on a completely different clock.

A template only helps once something sends it at the right moment. Load one template by hand first. Then use the automation settings inside your WhatsApp Business platform to send it on its trigger, for example two days after delivery.

---

## Take-home

Put the SOPs where your team already looks. A folder nobody opens is the same as not writing them. Keep the WhatsApp templates one click from the inbox, since that is where most of them get used.

**Next:** [Session 09, Growth Analyst](session-09-growth-analyst.md)
