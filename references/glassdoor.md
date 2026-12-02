# Glassdoor

## Jobs

Params: `engine: "glassdoor_jobs"`, `q` (keep it broad, e.g. "php developer"), `location` (a city with
its state or country, e.g. "Manchester, England" or "Austin, TX"), `date_posted: 30`, and
`json_restrictor: "jobs_results[].{title,company_name,company_id,company_rating,location,salary_range,salary_source,days_since_posted,skills,link}"`.
Up to 30 a page. One broad query per place: a narrower one ("laravel developer") came back empty or
nearly so. Don't set `job_type` or `seniority_level`: with them a search came back empty, so filter those
yourself. For remote, `location` set to the country and `remote: true` (a boolean) mostly returns remote jobs, but
some on-site ones leak in: check each `location`. `min_salary` and `min_rating` are untested.

Glassdoor is strongest in the US, where it gave employer-provided salaries and ratings. In two UK test
runs it returned a handful of jobs and none made the shortlist, so `SKILL.md` leaves it out outside the
US unless the user asks. If it returns nothing useful, carry on without it and don't retry other queries.

Each job has `company_name`, `company_rating`, `company_id`, `location`, `salary_range` (`min`,
`median`, `max`, `currency`, `period`), `salary_source`, `days_since_posted`, `skills`. Prefer its rating
over other sources' when merging, and its salary only when `salary_source` is `employer_provided`; a
`glassdoor_estimate` is a guess.

## Reviews

Only for jobs with a `company_id`, at most three. Params: `engine: "glassdoor_reviews"`, `employer_id` (the job's
`company_id`), `sort_by: "newest"`, `num: 10`, `job_title` for reviews from people in a similar role, and
`json_restrictor: "reviews[].{title,rating,pros,cons,date}"`. Summarise in two lines: what people praise,
what they complain about, and how recent the reviews are. Quote nothing identifying, about a reviewer or
anyone they name.

Score with the employed rubric in `references/employed-rubric.md`.
