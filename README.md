# Internship Job Agent (No-Code, AI-Assisted)

An automation I built to cut down the time I spend finding and sorting product management internships. It reads job alerts from my inbox, pulls out each role, keeps only the ones I actually want, grabs the full job description, and saves everything to a single tracker with no duplicates.

Built with **Zapier** (Gmail, AI by Zapier, Looping, Filter, Zapier Tables). No code.

> **Status:** Part 1 (job collection) is live. Parts 2–4 are in progress. See [Roadmap](#roadmap).

---

## The problem

I'm applying for Summer 2027 internships in product management, AI product management, project management and program management. Job alerts arrive all day, and each one mixes good matches with roles I'd never apply for (supply chain, quality, operations). Every day I was:

- opening a dozen alert emails,
- clicking through to read each description,
- deciding which ones were worth it,
- and losing track of what I'd already seen.

That's hours a week spent on sorting instead of applying.

## The goal

Get **25–50 relevant roles a day** into one place, each with its full job description, so my time goes into tailoring applications rather than searching.

---

## How it works

```mermaid
flowchart TD
    A[Jobright alert arrives in main Gmail] -->|Gmail filter forwards only Jobright mail| B[Dedicated job-alerts Gmail]
    B --> C[Zapier trigger: new matching email]
    C --> D[AI step: extract every job from the email]
    D --> E[Loop: handle one job at a time]
    E --> F{Filter: is it a PM / project / program internship?}
    F -->|No| X[Skip]
    F -->|Yes| G[AI step: open the job link and copy the full description]
    G --> H{Already in the tracker? Match on job link}
    H -->|Yes| Y[Skip duplicate]
    H -->|No| I[Add row to Internship Jobs table, status = New]
```

![Zap overview](screenshots/01-zap-overview.png)

| Step | What it does |
|---|---|
| 1. Gmail trigger | Picks up new Jobright alerts in a dedicated inbox |
| 2. AI extraction | Turns one email into a list of jobs: company, title, location, salary, match score, link |
| 3. Loop | Sends each job through the rest of the flow separately |
| 4. Filter | Keeps titles containing "intern" plus "product", "project manag" or "program manag" |
| 5. AI description | Opens the job page and copies the full description |
| 6. Find or create record | Checks the tracker for the job link; adds the job only if it's new |

---

## Key product decisions

**1. A separate inbox for privacy.**
Connecting Gmail to an automation tool gives it access to the whole inbox. Rather than expose my personal email, I set up a Gmail filter that forwards *only* Jobright alerts to a separate account, and connected that account instead.

![Gmail forwarding filter](screenshots/07-gmail-forwarding-filter.png)

**2. Duplicate check on the job link.**
The same role shows up in several alerts. The job link is the one field that's unique per posting, so the tracker matches on it and skips anything already saved.

![Duplicate check](screenshots/06-duplicate-check.png)

**3. Fixing a filter that was too loose.**
My first filter accepted any title containing "PM" or "program". Because matching ignores capital letters, "pm" also matched words like "equi**pm**ent" and "develo**pm**ent", and "program" matched "programming". I replaced the short keywords with phrases ("project manag", "program manag") so only the right roles get through.

![Filter fix](screenshots/04-filter-fix.png)

**4. Data shaped for the tracker, not the email.**
The AI originally returned match scores as "79%", which a number column rejects. I changed the prompt to return plain numbers. I also switched the job description column to long text, because the default 255-character limit would have cut off almost every description.

![AI extraction output](screenshots/03-ai-extraction-output.png)

**5. Honest resume scores (for Part 2).**
The plan is to tailor my resume to each role and aim for a high match. The AI is instructed to reword and reorder only what I've actually done, never to add skills or experience. If a role needs something I don't have, I'd rather see an honest lower score than walk into an interview defending a line I can't back up.

---

## What I learned

- **Test with data that actually reaches every step.** My sample email's first job was a supply chain role, so the filter (correctly) stopped it, and the later steps couldn't be tested from the editor. The first live run became the real test.
- **Small wording choices in filters matter.** Two letters ("pm") would have flooded the tracker with irrelevant jobs.
- **Privacy is a design choice, not an afterthought.** The separate inbox took ten minutes and removed the biggest risk.
- **AI output needs a contract.** Telling the model the exact format (numbers only, blank if missing, one item per job) made every step after it more reliable.

---

## Results

*To be updated after the agent has run for a week or two.*

| Metric | Result |
|---|---|
| Alerts processed per day | _TBD_ |
| Relevant roles saved per day | _TBD_ |
| Duplicates skipped | _TBD_ |
| Time saved per week (estimate) | _TBD_ |

---

## Roadmap

- [x] **Part 1: Collect jobs** — alerts → filter → full description → tracker
- [ ] **Part 2: Tailor resume** — for each new job, create a tailored resume from my master resume in Google Docs, with an honest match score and missing keywords
- [ ] **Part 3: Daily digest** — one email a day with every role, its description, score and resume link
- [ ] **Part 4: Track applications** — when I approve a role, add role, description, start date and salary to Notion
- [ ] **Add LinkedIn alerts** as a second source feeding the same tracker

---

## Repo contents

```
README.md
prompts/
  job-extraction-prompt.md
screenshots/
  01-zap-overview.png
  02-ai-extraction-prompt.png
  03-ai-extraction-output.png
  04-filter-fix.png
  05-table-columns.png
  06-duplicate-check.png
  07-gmail-forwarding-filter.png
  08-zap-live.png
  09-long-text-field.png
```

Personal details (email addresses, folder names, job tracking links) are blurred in all screenshots.

---

**Ann Biji Abraham** · M.S. Engineering Management, Northeastern University
