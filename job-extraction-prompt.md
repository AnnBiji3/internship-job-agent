# Job extraction prompt (Step 2, AI by Zapier)

Used to turn one Jobright alert email into a clean list of jobs.

```
You are reading a Jobright job alert email. Extract EVERY job listed in the email,
including jobs in the 'More Great Matches Posted in the Last 24 Hours' section and
any other section. Emails may contain one job or many. For each job return:
company name, job title, location, salary (leave blank if not shown), Jobright
match score as a number only (for example 79, not 79%), and the job link from the
'Apply Now' button (use the href URL from the HTML). Do not invent details; leave
a field blank if it is not present. Return one item per job.
```

## Why it is written this way

- **"Extract EVERY job"**: Jobright packs extra matches below the main alert. An early version only picked up the top section.
- **"Use the href URL from the HTML"**: the first version read the plain-text body and missed every link.
- **"Number only"**: the table stores the score as a number, and "79%" was rejected.
- **"Do not invent details"**: blank is better than a guessed salary or location.
