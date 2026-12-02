---
name: job-match
description: Match a JSON Resume (resume.json) to open jobs, employed or freelance, and rank them with honest reasons, using SerpApi's Google Jobs, Indeed, Glassdoor and Upwork APIs through the SerpApi MCP server. Use when someone asks to find jobs for their resume or CV, which jobs or freelance work fit them, or whether a specific job is worth applying to.
---

# Job match

Find open jobs that fit a resume in JSON Resume format, and rank them with honest reasons.

## Before you start

- You need the SerpApi MCP server's `search` tool. If it's missing, tell the user to add it, for example in
  Claude Code: `claude mcp add --transport http serpapi https://mcp.serpapi.com/mcp --header "Authorization: Bearer $SERPAPI_KEY"`, and stop.
- Find the resume: the path the user gave, or `resume.json` in the working directory. It should have
  `skills` and `work`. If it doesn't look like JSON Resume, say so and stop.
- Ask once, in one message, for anything you don't know: employed, freelance or both; where (city and
  country, remote, or both), offering the resume's `basics.location` city and country as the default;
  lowest acceptable salary or rate, and its currency; full-time, part-time or contract.

## Privacy

Send SerpApi only skill keywords, filter values, job IDs, and the city, region and country the user agreed
to. Never send anything else from `basics` (name, email, phone, URL, profiles, address, postal code) or anything from
`references`.

## Steps

1. From `skills[].name`, `skills[].keywords` and `projects[].keywords`, pick the two or three strongest
   skill queries. Work out years of experience from `work[]` dates: under 2 is entry, 2 to 5 mid, over 5
   senior. For employed work, make each query a job title with the level, e.g. "senior php developer";
   for Upwork, a skill or framework, as `references/upwork.md` says.
2. Pick the sources, and read each one's reference file before searching it:
   - Employed, in the US: `references/google-jobs.md` and `references/glassdoor.md`, and
     `references/indeed.md` only if those two return few matches.
   - Employed, anywhere else: `references/google-jobs.md` alone. Glassdoor rarely has relevant jobs
     outside the US; use it there only if the user asks.
   - Remote, for employed work: see "Remote" in `references/google-jobs.md`. Upwork is always remote.
   - Freelance: `references/upwork.md`.
3. Search Google Jobs (and Indeed, if used) with each query for the user's city, and Glassdoor with one
   broad query per place, one page each. Every search, on every source, uses `mode: "compact"` and the
   `json_restrictor` its reference file gives. Without the restrictor, one Google Jobs page is too big to read. If the user
   wants remote as well as a city, don't run separate remote searches: remote jobs in that country
   turn up in the city searches. Run the remote search only when the user wants remote and gave no city.
4. Merge the same job across sources by company and title (and location, unless remote). Keep every
   source's link, and the best data from each: salary, rating, posting date.
5. Shortlist eight to ten employed jobs by skill overlap, pay against the floor, seniority and location;
   for Upwork, five to eight, as its reference says. Leave out jobs whose whole pay range is below the
   floor, jobs outside the area that aren't remote, and fixed-term jobs when the user asked for permanent
   work, and say how many you left out.
6. Score each out of 100 with the rubric for its kind of work: `references/employed-rubric.md`, or the
   one in `references/upwork.md`. For US employed jobs only, fetch Glassdoor reviews, as `references/glassdoor.md`
   says, for up to three of the best-ranked jobs that have a `company_id`; if none has one, say so.
7. Drop Indeed's `sponsored` jobs that aren't in the field searched. Give each job a "Check" column
   listing its flags: older than 30 days; no pay given; posted by a recruiter; "Anywhere" with country
   eligibility unconfirmed; a location that looks like a placeholder (a small place the description
   never mentions, or the same place on unrelated jobs from one site); only on an aggregator (a site
   that reposts listings from elsewhere, such as JobLeads, BeBee or Talents by StudySmarter, rather than
   the employer's site, its applicant tracking page, a recruiter's own site, or a board employers and
   recruiters post to directly, such as LinkedIn, Indeed or Reed); details that don't agree (the company
   name doesn't match the description, or a link goes to a different job); and a contract when the user
   asked for permanent work, including one that only promises a path to permanent. A missing posting
   date isn't a flag; the rubric already scores it. Mark a job "verify first" only when its eligibility
   or employer is in doubt, its details don't agree, or it has three or more flags.

## Report

A table ranked by score: title (linked), company, where, pay, posted, source(s), score, check. Then for each of
the top three: why it fits, quoting the resume's own highlights; the gaps; what reviewers say, if
fetched; and an opening line for an application. End with how many searches the run used.

## Rules

- Never invent or stretch experience. Every claim in a reason or an opening line must come from the resume.
- Never apply, message anyone or submit anything. This skill only finds and ranks.
- If a search fails, say which one and carry on with what you have.
