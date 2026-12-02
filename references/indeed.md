# Indeed

US jobs only, and an extra rather than a first choice: a niche search like "senior php developer" can
come back almost entirely as sponsored jobs from other fields.

Params: `engine: "indeed_jobs"`, `q`, `l` (a US city, ZIP or "Remote"), `radius` in miles (0, 5, 10, 15,
25, 35, 50, 100), `jt` (`fulltime`, `parttime`, `contract`, `temporary`, `internship`), `fromage`
(1, 3, 7 or 14 days), `sort: "date"`, and
`json_restrictor: "jobs_results[].{title,company_name,location,salary_range,posted_at,rating,job_types,sponsored,link}"`.

Each job has `company_name`, `location`, `salary_range` (`min`, `max`, `period`, `currency`),
`posted_at`, `rating`, `job_types`, `benefits`. When few jobs match, Indeed fills the page with
sponsored jobs of any type, marked `sponsored: true`: drop those outside the field searched.

Score with the employed rubric in `references/employed-rubric.md`.
