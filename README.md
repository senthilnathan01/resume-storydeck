<p align="right"><em>LLM-drafted from raw, yapped inputs via Muesli/Wispr Flow-style voice capture; not fully reviewed yet.</em></p>

# Resume Storydeck

A fun idea: turn dense, tiny-font, text-heavy resumes into readable, visual, recruiter-friendly formats without changing the truth of the candidate's work.

## Why

Many resumes are technically impressive but mentally exhausting to read. They are often tightly packed into one page, written in small fonts, filled with bullets, and optimized for density instead of comprehension.

That can be unfair. A strong candidate may have done genuinely impactful work, but the resume format can make that work hard to notice. People are busy, attention is limited, and recruiters or hiring teams may not have the energy to carefully parse every dense line.

This idea started from seeing resumes that were full of good work but hard to read. The problem is not that people should stop writing serious resumes. The problem is that the same information may need a better presentation layer.

## Idea

Build an app that takes a normal resume and converts it into a more readable format: a short storydeck, visual profile, recruiter brief, or slide-style summary.

The candidate can still submit the normal resume when required. But the app creates an easier-to-read version that helps humans quickly understand:

- Who this person is
- What they have built
- What impact they created
- What skills they actually used
- Why their work matters

## Why This Could Matter

AI may already be heavily involved in resume screening and shortlisting. But at the end of a hiring process, humans still read, compare, and discuss candidates. The final human-readable format still matters.

If humans are going to read resumes, the format should help them understand good candidates faster instead of forcing them through a wall of tiny text.

This idea may also generalize beyond resumes. Any dense profile, project summary, grant application, portfolio, or achievement record could be converted into a clearer, more readable format.

## What It Does

- Accepts a normal resume as input.
- Extracts only the facts present in the resume.
- Converts the resume into a readable storydeck or visual summary.
- Highlights projects, impact, skills, education, experience, and achievements.
- Uses larger sections, better hierarchy, and less cognitive load.
- Produces formats that are easy for recruiters, hiring managers, and interviewers to skim.
- Keeps the original resume available as the source of truth.
- Avoids inventing achievements, metrics, skills, or claims.
- Lets the candidate review and approve the generated version before sharing it.

## Core Principles

- Make resumes easier to read, not less serious.
- Do not hallucinate or exaggerate.
- Every generated claim must trace back to the original resume.
- Preserve the candidate's actual work and impact.
- Optimize for human comprehension, not just ATS parsing.
- Let candidates control tone, format, and what gets emphasized.
- Treat this as a presentation layer over the resume, not a replacement for truth.

## Possible Formats

- One-page recruiter brief
- Slide deck
- Visual timeline
- Project-first profile
- Impact-first summary
- Interview prep sheet
- Portfolio landing page
- Role-specific version for a target job

## MVP Questions

- What is the best first format: slideshow, recruiter brief, visual resume, or portfolio page?
- How can the system make dense resumes readable without removing important details?
- How can every generated sentence be grounded in the original resume?
- How should the app prevent hallucinated metrics, fake skills, or exaggerated claims?
- Should the app show citations from each generated point back to the original resume line?
- How should it handle resumes that are badly written but contain strong work?
- Should candidates be able to choose tones such as formal, startup, research, product, or engineering-heavy?
- Can the system create different versions for recruiters, hiring managers, interviewers, and ATS systems?
- Is this only for resumes, or can the same idea apply to portfolios, project reports, grants, and applications?
- How should the app measure whether the new format is actually easier to read?

## First Version

Start with a resume-to-storydeck converter. The user uploads a resume, the app extracts structured facts, generates a short slide-style summary, and shows the original resume alongside the generated version for verification.

The first version should focus on trust. It should make the resume easier to read while clearly showing that every point came from the original document.
