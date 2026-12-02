# Google Jobs

Params: `engine: "google_jobs"`, `q` (the skill query and a title, e.g. "senior php developer"),
`location` (the agreed city, region and country, e.g. "Manchester, England, United Kingdom"), `gl` (Google's
country code, which is `uk` for the United Kingdom, not the resume's `GB`), `hl` (the user's language,
usually `en`), and
`json_restrictor: "jobs_results[].{title,company_name,location,via,detected_extensions,description,share_link,apply_options}"`.
A page without the restrictor is about 70,000 characters; with it, it's readable. Keep `description`:
skills fit and spotting recruiters both need it. Up to 10 results a page, and one page per
query is enough; the restrictor leaves out the pagination and filter fields anyway.

Each job has `company_name`, `location`, `via` (the board it came from), `detected_extensions`
(`posted_at` like "4 days ago", `salary` as text, `schedule_type`), `job_highlights` and `apply_options`.
Salary is text: read the numbers and the period ("an hour", "a year") before comparing. Many jobs have
no `posted_at`, and many are posted by recruiters: the `company_name` is then the agency, and the
description usually says "our client" or "we're working with". "senior" in `q` doesn't filter by level. When the
`location` field and the description disagree about where or how remote a job is, trust the description.

Links: use the first `apply_options` link whose page is plainly the same job; some point to a different
job entirely. Otherwise use `share_link`. Distrust salaries that can't be real ("£100 to £125 a year").

Results vary a little between identical searches, so don't re-run a search to get a field you left out.

## Remote

When the user also gave a city, don't search for remote separately: the city searches return remote
jobs in that country, and in testing they were the better ones. For remote only, search with "remote" in
`q` and the country as `location`. Most results come back marked "Anywhere", which may be open worldwide
or limited to another country or region: read the description for eligibility, flag the job when it
doesn't say, and drop it when it names another country only.

Don't use `google_jobs_listing` for ratings or links: in testing it returned nothing useful for small
employers and recruiters, which is most of what Google Jobs shows.

Score with the employed rubric in `references/employed-rubric.md`.
