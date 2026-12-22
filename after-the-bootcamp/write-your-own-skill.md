# Write your own teammate

**Time:** 20 minutes, at home
**You walk out with:** an eleventh teammate that does a job you repeat every week, written by you

During the live day you used teammates somebody else wrote. A teammate is a text file of instructions, and you can write the next one. Do it in the first week, while the day is fresh.

## Pick the job

Choose a job that passes three tests:

- You or your team do it **every week**.
- You could **explain it to an intern** in ten minutes.
- You can tell a **good result from a bad one** when you see it.

Examples founders have asked for: a weekly MIS report, replies to wholesale enquiries, a hiring tracker, the weekly WhatsApp broadcast, a returns check.

## Steps

**1. Start a new chat** in your bootcamp folder, in the Code tab.

**2. Paste this and fill in the four square brackets.** Change nothing else.

```
I want a new teammate called [name-with-dashes]. Its job: [what it should do, in one or two sentences]. It must read CLAUDE.md first. It also reads [which files or folders in brand-brain/ or my-work/ it needs, or "nothing else"]. It saves its work in my-work/[name-with-dashes]/ and writes a short dated index file there, like the other teammates do. Create it as a skill at .claude/skills/[name-with-dashes]/SKILL.md. Ask me questions about how I want this job done before you write it. Do not guess.
```

A filled-in example:

```
I want a new teammate called mis-executive. Its job: build my weekly business report with orders, revenue, returns and ad spend by channel, and tell me the three numbers that moved most. It must read CLAUDE.md first. It also reads the order and ad exports in brand-brain/ and the latest index in my-work/growth-analyst/. It saves its work in my-work/mis-executive/ and writes a short dated index file there, like the other teammates do. Create it as a skill at .claude/skills/mis-executive/SKILL.md. Ask me questions about how I want this job done before you write it. Do not guess.
```

**3. Answer its questions.** This is where it learns how you want the job done. Be specific.

**4. Read the file it wrote.** Click `.claude/skills/[name]/SKILL.md` in the chat. Change one line yourself, or add a rule it missed. It is your teammate.

**5. Test it in a new chat.** Type `/` and your teammate is in the list. Run it:

```
/[name-with-dashes]
```

**6. Fix what is off.** Either tell it, "update the skill so it always does X", or open the SKILL.md and change the line. Run, judge, fix the file. Three rounds and it is yours.

## Where things go

- **The teammate's instructions:** `.claude/skills/[name]/SKILL.md`
- **What you feed it:** `brand-brain/`, the same place as everything else
- **What it makes:** `my-work/[name]/`
- **Your Chief of Staff** finds the new teammate through its index file. If it does not, say: "I have a new teammate called [name]. Add it to your roster and to my command center."

## Skill or agent?

Make a **skill** when you want to work with it: it asks, you answer, it writes. Make an **agent** when it should run a long job from start to finish without asking you anything. Start with a skill. To get an agent, change the paste to say "Create it as a subagent at .claude/agents/[name].md" and you call it with "Use the [name] agent to ...".

## Check it worked

- [ ] `.claude/skills/[name]/SKILL.md` exists and you changed at least one line by hand
- [ ] Typing `/` shows your teammate in the list
- [ ] It saved its work in `my-work/[name]/` with an index file

## If it breaks

**My teammate ignores my brand voice or my rules.**
It is not reading `CLAUDE.md` early enough. Open the SKILL.md and make step 1 "read CLAUDE.md before doing anything".

**It did not show up in the `/` list.**
Start a new chat. If it is still missing, ask: "Does .claude/skills/[name]/SKILL.md exist? Show me its first five lines."

**It did not start when I described the job in plain English.**
Its `description` line does not carry the words you used. Open the SKILL.md and add your phrasing to the description.

**It does too much, or too little.**
Tell it what the finished work should contain, as a list. Ask it to update the skill with that list.
