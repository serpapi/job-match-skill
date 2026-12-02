# job-match

An agent skill that reads your resume in [JSON Resume](https://jsonresume.org/schema) format, searches
open jobs through [SerpApi's MCP server](https://github.com/serpapi/serpapi-mcp), and ranks the ones
that fit, with reasons taken from your own resume and the gaps it can't cover.

It handles employed work through Google Jobs, Glassdoor and Indeed, and freelance work through Upwork.
It's plain Markdown with no scripts, so it works in any agent that supports
[Agent Skills](https://agentskills.io) and MCP.

## Install

1. Add SerpApi's MCP server to your agent, with your [SerpApi API key](https://serpapi.com/dashboard) in `SERPAPI_KEY`. In
   Claude Code:

   ```bash
   claude mcp add --transport http serpapi https://mcp.serpapi.com/mcp --header "Authorization: Bearer $SERPAPI_KEY"
   ```

   Other agents take the same URL and header; see the
   [MCP server's README](https://github.com/serpapi/serpapi-mcp#readme) for each one.

2. Clone this repo into your agent's skills folder as `job-match`. For Claude Code:

   ```bash
   git clone https://github.com/serpapi/job-match-skill.git ~/.claude/skills/job-match
   ```

   Other agents read skills from their own folder; clone it there instead, or copy `SKILL.md`,
   `references/` and `examples/` into a `job-match` folder.

## Use

Point your agent at your resume and ask:

```text
Here's my resume at ./resume.json. Which jobs should I apply for?
```

Before it searches, it asks once for what a resume doesn't say: employed or freelance, where (it offers
your resume's city and country as the default), your lowest salary or rate, and the hours or contract
type you want. Then it returns a ranked table, and for the top three: why each one fits, the gaps, and
an opening line for an application.

`examples/sample-resume.json` is a made-up resume to try it with.

## What it sends

Your resume stays with the agent. SerpApi receives skill keywords, filter values, job IDs, and the
city, region and country you agreed to, and nothing else: no name, contact details, profiles, address or references.

## What it costs

Every search counts against your SerpApi plan. In UK testing, an employed search took three to six
searches, and a freelance search about eight to twelve, most of them for job details. The report ends with the number the run used.

## Where it works best

| Source | Used for | Notes |
|---|---|---|
| Google Jobs | Employed work, any country | The main source everywhere |
| Glassdoor | Employed work, US | Adds employer ratings, salaries and reviews; left out elsewhere, where it rarely had relevant jobs |
| Indeed | Employed work, US | A fallback when the others return few matches |
| Upwork | Freelance work | Job details add proposal counts, client history and spend |

Outside the US, most strong matches are posted by recruiters or listed on sites that repost jobs from
elsewhere, so expect more jobs marked "verify first" and fewer employer ratings.

## What it won't do

It never applies, messages anyone or submits anything; it only finds and ranks. And it never invents or
stretches experience: every claim in a reason or an opening line comes from your resume.

## Files

```
job-match-skill/
├── SKILL.md                    what the agent follows
├── references/
│   ├── google-jobs.md          one file per source, read only when it's used
│   ├── glassdoor.md
│   ├── indeed.md
│   ├── upwork.md
│   └── employed-rubric.md      scoring for salaried jobs; Upwork's is in upwork.md
├── examples/
│   └── sample-resume.json
├── README.md
└── LICENSE
```

## Licence

MIT. See [LICENSE](LICENSE).
