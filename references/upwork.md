# Upwork (freelance)

## Search

Params: `engine: "upwork_jobs"`, `q` (one skill or framework per search, e.g. "laravel"; run the two
strongest; a bare "php" brings back mostly WordPress jobs, so use frameworks unless the user does
WordPress, and don't retry a query that comes back thin),
`sort_by: "newest"`, `num: 20`, `experience_level`, `job_type` (`hourly` or `fixed`), `hours_per_week`
(`less_than_30` or `more_than_30`) as they apply, and
`json_restrictor: "organic_results[].{job_id,title,link,job_type,experience_level,hourly_budget,budget,hours_per_week,project_length,skills,posted_at}"`.
Use `mode: "compact"` for every Upwork call. Without the restrictor, a page of 50 is well over 100,000
characters. There's no second page and no rate filter, so filter pay yourself. Budgets are in US dollars:
convert the user's floor if they gave another currency.

`experience_level` from the resume: entry is `entry`, mid is `intermediate`, senior is `expert`. For
senior, search `expert` first; if a query returns fewer than 10 relevant jobs, run it once more with
`intermediate`, because many jobs are tagged that way. Score a senior on an `intermediate` job about 12
of 15 for experience.

Merge results by `job_id`. Drop jobs whose `hourly_budget.max` (or fixed `budget`) is below the floor.
Keep jobs with no budget given, and flag them. `hours_per_week` only says under or over 30: when the user
gave a number, read the real hours in the description in the details step.

## Details

Shortlist five to eight by skill overlap, budget against the floor and experience level. For each:
`engine: "upwork_job_details"`, `job_id`, and
`json_restrictor: "error,job_details.{status,posted_at,description,job_type,hourly_budget,budget,hours_per_week,contract_to_hire,freelancer_location,activity},client_information.{location,member_since,total_spent,hires}"`.

- `freelancer_location` is "Worldwide" or a country. When it names a country other than the user's
  (read it from the resume's `basics.location.countryCode`, which stays local), drop the job and say how
  many were dropped. If drops leave fewer than five, fetch details for the next best from the search.
- Some jobs return the error "Upwork only shows this job to logged-in users." Keep the job, score skills
  fit from its title and skills, competition and client at about 7 of 15 each, and flag "details
  hidden". Its country eligibility is unknown, so it's "verify first".
- There's no company name. Use the client's country and size in the Company column, e.g. "US client,
  87 hires", and "Remote" in Where.

## Score

Out of 100:

- Skills fit, 40: the title, skills and description against the resume.
- Experience fit, 15: the job's level and any years it asks for, against the resume.
- Budget, 15: a range at or above the floor scores 15; a range that straddles it about 8; no budget 5.
- Competition, 15: from `activity`. `proposals` is a band as text, such as "50+": under 10 scores 15, 10 to
  20 scores 12, 20 to 50 scores 8, 50+ scores 5. Take 2 off for 10 or more `interviewing`, and add 2 if the
  client viewed it in the last two days. Many jobs show "50+", so read the other two.
- Client, 15: from `client_information`. 10 or more hires and over $10,000 spent scores 15; a few hires
  or under $10,000 about 8; no hires and no spend about 3 (flag "new client").

Check flags, beside the ones in `SKILL.md`: not `Open`; the client hasn't viewed it in seven days;
details hidden; new client; no budget given; real hours above what the user said.
