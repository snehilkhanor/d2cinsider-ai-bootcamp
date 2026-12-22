# Your AI team: cheat sheet

Everything lives in one folder on your laptop: `d2cinsider-ai-bootcamp`. A printable copy of this page is [`cheat-sheet.pdf`](cheat-sheet.pdf).

## 1. What is in the folder

| | |
|---|---|
| `CLAUDE.md` | Your brand profile. Every teammate reads it first. Made in Session 01 |
| `brand-brain/` | Your material: reviews, products, competitors, numbers, your own writing |
| `my-work/` | What your teammates made. One folder each. Start with the index file |
| `prompt-library.md` | Every prompt from the day, in order. Copy from here |
| `session-01` ... `session-10` | Step by step for each teammate, with what to do when it breaks |
| `examples/` | Two sample brands, fully worked. Look here to see what good output looks like |
| `after-the-bootcamp/` | Write your own teammate, share with your team, connect your store |

## 2. Run a teammate, five steps

1. Open the Claude app. Click the **Code** tab. Check the folder under the prompt box is your bootcamp folder.
2. Start a **new chat**.
3. Type the command or paste the prompt from the table below. Press Enter.
4. Answer its questions. If it asks for a scope, choose **Default**. If it offers more work, say **park it for later**.
5. Click the **index file** it names. Read the flags. Correct one thing.

**To open a file or see your folder**

- Click any file name in the chat. It opens beside the chat.
- To browse the folder: click **Show side panel** at the top right, then **Files**.
- Done reading? Close the file's tab with its **x**. The chat is still there.

## 3. Your ten teammates

| Teammate | Type this | Its work lands in |
|---|---|---|
| 01 Brand Strategist | `/brand-brain` | `CLAUDE.md` |
| 02 Competitive Analyst | `/market-analyst` | `my-work/market-analyst` |
| 03 Customer Researcher | `/voice-of-customer` | `my-work/voice-of-customer` |
| 04 Content Director | `Use the content-lead agent to produce this month's content.` | `my-work/content-lead` |
| 05 Ad Creative Lead | `Use the performance-marketer agent to build this month's ads.` then `/creative-brief` | `my-work/performance-marketer` |
| 06 Marketplace Manager | `/pdp-writer` and `/marketplace-editor` | `my-work/storefront-specialist`, `my-work/marketplace-editor` |
| 07 Ops Lead | `/ops-manager` | `my-work/ops-manager` |
| 08 Support and Retention | `/retention-manager` | `my-work/retention-manager` |
| 09 Growth Analyst | `/growth-analyst` | `my-work/growth-analyst` |
| 10 Chief of Staff | `Use the captain agent to produce my 90 day roadmap.` | `my-work/captain` |

## 4. Give it a file

Drag the file into the chat, or paste the text, and say what it is: "these are my reviews, save them into brand-brain". Any format. Raw is fine. Put your logo and product photos in `brand-brain/product-images/` and attach them whenever you make an image. For Excel, save as CSV first. To point at a file already in the folder, type **@** and pick it.

## 5. Six rules

1. **The first answer is a draft.** Read it and tell it what is wrong.
2. **Thin in, thin out.** Add more reviews and numbers to `brand-brain/`, then run the teammate again.
3. **Look for evidence.** Good output has counts, quotes and a named source.
4. **Nothing is published.** You copy the draft into your store, ads or WhatsApp yourself.
5. **Save your usage.** When a teammate offers more work during the day, park it for later. Check with `/usage`.
6. **Order matters.** 01 first, then 02 and 03. The others build on them.

## 6. Stuck

| | |
|---|---|
| Teammates missing from the `/` list | Wrong folder or wrong tab. Choose the bootcamp folder under the prompt box, in **Code** |
| It says a report is missing | Run the earlier teammate first |
| It has run for a long time | Nothing changed in 3 minutes: stop it, start a new chat, run it again |
| A file will not open | Ask: "Give me the full path of the file you just wrote" |
| How much of my plan is left | Type `/usage` |
| Anything else | Ask: "Something is wrong. Check this folder and tell me what is missing" |

## 7. After today

- **Monday:** your weekly brief runs by itself. Find it under **More**, then **Scheduled**. The app must be open and the laptop awake.
- **Monthly:** run the Customer Researcher on new reviews, then the Content Director.
- **Any time:** update your brand profile with `/brand-brain --rebuild`.
- Open `my-work/command-center.md` to see everything in one place.
