
---
name: avature-job-scraper
description: Extract job postings from company career websites powered by Avature. Use when users want to discover, collect, filter or export job listings from Avature-based career portals.
---

# Avature Job Scraper

## Purpose

Find and extract job postings from company career websites powered by Avature.

## When to use

Use this skill when the user wants to:
- Search for job opportunities.
- Extract job listings from Avature career portals.
- Collect job information from multiple companies.
- Export job listings for further analysis.

## Workflow

1. Ask the user for the target Avature career website URLs.
2. Ask for optional search filters such as job title, location or keywords.
3. Inspect the available scraper scripts and dependencies.
4. Execute the appropriate scraper using the documented interface.
5. Collect the extracted job postings.
6. Present the results in a structured format.
7. Export results to CSV or JSON when requested.

## Requirements

- Python 3.10+
- Install dependencies from requirements.txt.
- Follow the project's documented execution instructions.

## Output

Return available job information, including:
- Job title
- Company
- Location
- Job description
- Application URL
- Publication date, when available

Do not invent missing information.

## Limitations

- Only supported Avature-based career portals are covered.
- Some websites may restrict automated access.
- CAPTCHA challenges must be handled through the website's permitted manual flow.
- Results depend on the availability and structure of the source websites.

## Safety

- Never bypass authentication or access controls.
- Never expose credentials, cookies or API keys.
- Respect website terms and applicable restrictions.
