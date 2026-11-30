---
name: linkedin-job-match
description: Search LinkedIn Jobs in Chrome for roles posted in the past 24 hours, compare each result with the user's resume or profile, and save relevant opportunities to TickTick. Use when the user asks to find matching recent jobs or run this LinkedIn-to-TickTick workflow.
compatibility: Requires Chrome browser control and connected TickTick tools.
---

# LinkedIn job match

## Inputs and background

- At the start of every run, ask for the job title, offering **Staff Software Engineer** as the default. Use that default when the user accepts it or leaves the title blank. Ask even if a prior run used the same title.
- Accept an optional location. Default to **Remote** if none is given. Ask only when the location is needed to resolve ambiguity.
- Use the resume or profile supplied for the run. If neither is available, ask for a resume file, LinkedIn profile URL, or concise background summary before judging fit. Read the current source each run. If it is inaccessible, ask for a usable replacement.

## Search and review

Use computer control in **Chrome** to search LinkedIn Jobs. Enter **only the requested job title** in LinkedIn's search field. Apply **Past 24 hours** and **Remote** through LinkedIn's filter controls. Use the location control for a different location if the user supplied one. LinkedIn may display selected filters as text alongside the title after they are applied. Verify the filter controls themselves are selected. Use the user's signed-in browser session if available. If LinkedIn requires login, a CAPTCHA, or other human action, pause for the user to complete it.

Inspect each result in the filtered set, including later pages or results revealed by scrolling. Open the job details to check the company, role, location or remote eligibility, posting age, responsibilities, and core requirements. Deduplicate repeated listings by job URL or company plus role. Exclude listings clearly outside the 24-hour window if the detail view contradicts the filter. Track how many listings you reviewed and why any could not be reviewed.

Compare each job with the user's actual background, seniority, skills, domain experience, and location constraints. Save roles with a substantive fit, including ones with reasonable gaps in optional requirements. Reject roles with a clear mismatch in core duties, required qualifications, seniority, or work location. Base fit judgments on experience and requirements shown in the available sources.

## Save matches to TickTick

Use the connected TickTick tools. Check whether the `oppo` tag exists and create it if needed. Before adding a match, check for an existing task for the same job URL so repeated runs do not create duplicates. Create one active task per new match with a title such as `Company — Job title`, the `oppo` tag, and a concise description containing the following.

- Company, job title, location or work arrangement, and job URL.
- Posting age or date as shown on LinkedIn.
- A short summary of the responsibilities and key requirements.
- Specific reasons the role fits the user's background, plus any material gaps.
- The hiring person or recruiter and profile link if LinkedIn identifies one. If the listing gives no contact, record that.

The workflow ends with saving matches in TickTick. It excludes applications and outreach. Report the reviewed count, matched count, tasks created, duplicates skipped, and any access or coverage limits. Link the saved jobs when URLs are available.
