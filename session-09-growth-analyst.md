# Session 09, Growth Analyst

**Time:** 50 minutes, 4:50 to 5:40
**Pace:** run the brief and open the dashboard in 15 minutes, the alarm and the estimates in 10, schedule and test it in 20, leave 5 spare
**Primitive:** Scheduled tasks, runs that happen on a timetable inside the desktop app
**Teammate hired:** 09, Growth Analyst (`/growth-analyst`)
**You walk out with:** your first weekly brief, a dashboard that opens with one click, and a scheduled task that produces it again every Monday without you asking

---

> **During the live day.** Start a new chat for this session. If a teammate asks you to pick a scope, choose **Default**. If it offers more work, reply **park it for later**. That saves your usage for the rest of the day, and the idea is kept in `my-work/parked.md` for you to pick up at home. Type `/usage` before you start to see how much of your plan is left. Some questions come with buttons: pick the first option unless you have a reason not to.

---

## Before you start

- [ ] `brand-brain/unit-economics.md` filled with your real numbers, however rough
- [ ] Your last 30 to 90 days of orders exported from your store as a CSV file and saved in `brand-brain/`. If you do not have it, use the sample file `examples/little-lab/sample-inputs/shopify-orders-28d.csv`
- [ ] Ad spend for the same period, as an export or a screenshot, if you run ads
- [ ] Customer Researcher and competitor reports in `my-work/`

---

## What this teaches

Two things, and the second is the one that changes your week.

**First, one alarm.** The brief surfaces the single number that needs your attention, not fifteen. If everything is flagged, nothing is. That constraint is what makes a weekly brief readable on a Monday morning rather than another dashboard you stop opening.

**Second, scheduled tasks.** Up to now, everything ran because you typed something. A scheduled task runs on a timetable. The brief lands whether or not you remember to ask, and the difference between a system you use and one you abandon is almost entirely this.

---

## Steps

### 1. Run the brief

```
/growth-analyst
```

It reads `CLAUDE.md`, your unit economics, and the exports in `brand-brain/`. **Founder-written numbers are the source of truth. Exported data is enrichment on top.** Where the two disagree by more than 20 percent, it surfaces the gap rather than silently picking one, and that disagreement is usually the most interesting thing on the page.

It produces four files:

| File | What it is |
|---|---|
| `<date>-brief.md` | The structured read, and what other teammates cite |
| `<date>-index.md` | A short pointer so other skills can find this week |
| `data/numbers.json` | Machine readable, with a weekly archive copy |
| `dashboard.html` | The visual read |

### 2. Open the dashboard

Click `dashboard.html` in the chat. It opens in the browser pane inside the app.

**Click `dashboard.html` in the chat and it opens in a panel beside the chat. It works on a double click from Finder or Explorer too**, with no server and no terminal, because the data is written into the file rather than fetched. That matters: you can send it to a cofounder and it just opens.

### 3. Read the alarm, and only the alarm

The alarm card is the most emphasised block on the page for a reason. It carries the metric, the movement, what is driving it, and one action naming who runs it.

**Everything else on the page is context for that one number.** Read it after.

### 4. Check what it says is estimated

If the brief opens with a banner saying it is running on partly estimated data, read that banner carefully. It names what is missing and how to fix it.

**A confident brief on stale numbers is worse than an honest empty one**, because it reads exactly as convincing. The banner is the skill protecting you from itself.

### 5. Do the action

Every brief ends with exactly one action for the week, and it is written so you could check later whether it worked: "should lift add to cart on the hero product by 5 to 10 percent", not "improve conversion".

Do it now if it takes ten minutes. Put it in your calendar if it does not.

### 6. Schedule it

This is the part that outlasts the day. In the same chat, paste:

```
Create a scheduled task that runs every Monday at 9:00 AM on this computer, in this folder. Each time it runs, it should run the growth-analyst skill for my brand, rebuild the brief, the numbers file and the dashboard for the last 7 days, and then reply with three things only: the headline, the one alarm in one line, and the path to the dashboard. When it is set up, tell me where I can see it and how to run it once now to test it.
```

**The "three things only" part is doing real work.** A weekly job that dumps four pages into your view gets ignored within a month. Short ping, detail in the file.

**Keep it as its own scheduled task.** If Claude offers to run the schedule "in this chat" or "in this thread", say no. That kind stops when the app closes or the laptop restarts, and it does not catch up. A normal scheduled task starts a fresh session each time and survives a restart.

To see it afterwards, look in the left sidebar: **More**, then **Scheduled**. That is also where you pause, change or delete it. You can create one there by hand too, if the paste does not.

### 7. Know its limits

Be clear about what you just set up, because the failure is silent:

- It runs **on your computer**, so the **app has to be open and the laptop awake** at the scheduled time.
- If the laptop is asleep on Monday at 9:00, expect the run to be late or missed. Check **Scheduled** to see when it last ran.

### 8. Test it before you trust it

Run it once now, the way the answer to your paste told you to. Confirm the reply is three short lines and the dashboard was rebuilt.

### 9. Save what you set up (at home)

```
Write my-work/growth-analyst/schedule-config.md describing what I just scheduled: the task name, when it runs, what it produces, how to pause it for a holiday and how to change the time.
```

Six months from now, you will not remember. The file will.

---

## Check it worked

- [ ] `my-work/growth-analyst/` has a brief, an index, `data/numbers.json` and `dashboard.html`
- [ ] The dashboard opens when you click it
- [ ] You can state the one alarm in a sentence
- [ ] The action is done or in your calendar
- [ ] Your Monday task is listed under **More**, then **Scheduled**, and you ran it once
- [ ] `schedule-config.md` records what you set up

---

## If it breaks

**Every number says "no data".**
It could not find your order export. Check the CSV file is inside `brand-brain/` and tell it the file name. If you have no export today, point it at the sample data and re-run on your own numbers at home.

**The brief and my own numbers disagree.**
Good. Read the gaps section. It will tell you which is stale rather than overriding either. Usually your written numbers are older than you think.

**It refused to compute CAC.**
No spend, or no order count. It will not invent a denominator. Connect the ad account or paste the spend.

**It only looked at the last 7 days, and I gave it months of orders.**
The weekly brief is about the last 7 days on purpose. With more than five weeks of data it also adds a month-on-month table. If you do not see one, ask: "Add the month-on-month table for all the data I gave you."

**The scheduled task did not run.**
The app was closed, or the laptop was asleep. Check **More**, then **Scheduled**, for when it last ran.

**The task ran but sent me four pages.**
Its instructions did not cap the reply. Edit the task and put the "three things only" paragraph back in.

---

## What good looks like

[`examples/gur-and-ghee/my-work/growth-analyst/`](examples/gur-and-ghee/my-work/growth-analyst/), including the dashboard. Open the dashboard file in a browser to see the shape you are aiming at.

**Read both briefs in that folder, the June one and the October one.** Same brand, four months apart. The June brief is built from exported files and says which numbers are estimates. The October brief is on live data and can see something June could not. That is the argument for scheduling this rather than running it once.

Read [`references/session-09-growth-analyst/monday-brief-spec.md`](references/session-09-growth-analyst/monday-brief-spec.md) for the full spec.

---

## Take-home

After four weeks you have four archived numbers files, and the brief can finally show you trends instead of snapshots. That is when this teammate becomes the most valuable one you have. Do not delete the archive.

**Next:** [Session 10, Chief of Staff](session-10-chief-of-staff.md)
