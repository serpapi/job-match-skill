# Employed rubric

Out of 100:

- Skills fit, 35: the job's title, highlights, description and skills against the resume.
- Seniority fit, 15: against years of work. One level off (a mid job for a senior) scores about 8; two
  levels off scores 0.
- Pay, 15: against the user's floor, in the same currency and period. When the salary field and the
  description disagree, use the more specific one (a full range beats an "up to" figure), and show both.
  A whole range at or above the floor scores 15; a range that starts below it scores by how much of it
  is above (about 8 when the floor is mid-range). A range that tops out at the floor scores about 3, and
  one entirely below it scores 0. "Up to" a figure with no lower bound scores as a range from half that
  figure. No pay given, or pay in a currency that can't be right for the job's country, scores 0 and is
  flagged.
- Location and remote, 15: against what the user said. Within about an hour's commute of the city
  scores about 12, and so does remote with occasional travel; remote with country eligibility
  unconfirmed, or a location that looks like a placeholder, scores about 8 and is flagged. On-site or
  hybrid outside the area the user agreed to scores 0.
- Employer, 10: Glassdoor `company_rating` or Indeed `rating`, out of 5. Unknown (no rating found, or a
  recruiter's post, even if the agency itself is rated) scores 5 and says so.
- Freshness, 10: full marks under 7 days, falling evenly to none at 30. No date given scores 5 and says so.
