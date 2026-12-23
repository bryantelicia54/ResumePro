# ResumePro (STARTER NAME)

**AI-Powered Resume Builder and Feedback Platform**

> Transforming resumes, building confidence, and preparing students for professional success.

## Overview

ResumePro is a proposed web application that helps college students, recent graduates, and early-career professionals improve existing resumes. Users will upload a resume, receive actionable feedback, review suggested edits, and export a polished version formatted using the Thurgood Marshall College Fund (TMCF) resume template as a reference.

The goal is not just to rewrite a resume, but to help users understand *why* changes make it stronger.

> **Project status:** Concept / planning. Features and technologies below are proposed, not yet implemented.

## Planned Features

- **Resume upload:** Accept PDF and Word (`.docx`) resumes.
- **Automated review:** Identify spelling, grammar, clarity, consistency, and formatting issues.
- **TMCF-aligned formatting:** Reorganize resume content into a consistent professional template.
- **Rubric-based feedback:** Evaluate presentation, grammar, content, experience, and skills, with specific improvement suggestions.
- **Stronger bullet points:** Recommend action-oriented language and measurable outcomes without inventing achievements.
- **Confidence Booster:** Prompt users to identify relevant projects, leadership, volunteer work, and transferable skills they may have overlooked.
- **Before-and-after review:** Let users accept or reject suggested edits.
- **Export:** Download an editable Word resume.

### Potential Future Enhancements

- Job-description matching and tailored recommendations
- Additional export formats
- Saved resume versions and user accounts

## How It Will Work

1. **Upload:** User submits an existing PDF or DOCX resume.
2. **Analyze:** The application extracts text and checks it against resume-writing criteria.
3. **Review feedback:** User sees strengths, weaknesses, and recommended improvements.
4. **Revise:** The application proposes corrected wording and TMCF-aligned formatting.
5. **Approve and export:** User reviews changes and downloads the final resume.

## Proposed Tech Stack

Frontend: HTML, CSS, JavaScript 
Backend: Python, FastAPI 
AI assistance: OpenAI API or Azure OpenAI
PDF parsing: PyMuPDF
Word processing/export: python-docx
Database (later phase): PostgreSQL
Hosting: Microsoft Azure

The final stack may change during development.

## Minimum Viable Product (MVP)

The first release will focus on:

1. Uploading a PDF or DOCX resume.
2. Extracting and preserving the user's information.
3. Providing rubric-based feedback and suggested corrections.
4. Generating an editable, TMCF-aligned Word resume.
5. Allowing users to review changes before export.

Authentication, job matching, and saved histories are outside the initial MVP scope.

## Responsible AI and Privacy

- Never fabricate employment, education, certifications, skills, or numerical achievements.
- Clearly distinguish suggested edits from verified user-provided information.
- Require user review before finalizing changes.
- Protect uploaded resumes, which may contain personal information.
- Define retention and deletion policies before launch.
- Avoid implying TMCF endorsement or affiliation; confirm permissions before distributing branded template assets.

## Project Structure (Planned)

```text
resumepro/
    frontend/       # User interface
    backend/        # API and resume processing
    templates/      # Authorized resume templates
    tests/          # Automated tests
    README.md
    .gitignore 

```

## Development Roadmap

- [ ] Finalize requirements and template usage permissions
- [ ] Design upload and feedback screens
- [ ] Build document upload and extraction
- [ ] Implement resume evaluation and suggestions
- [ ] Create TMCF-aligned DOCX output
- [ ] Add change review and approval
- [ ] Test with sample resumes and deploy MVP
- [ ] Explore job-description matching

## Getting Started

This project is currently in planning. Installation and run instructions will be added once the application scaffold and dependencies are established.

## Intended Audience

Students, internship applicants, recent graduates, and early-career professionals who want both a stronger resume and practical guidance on improving it.

## Attribution

**Disclaimer:** ResumePro is an independent project currently in development. Its proposed resume evaluation and formatting features are inspired by publicly available career-readiness resources from the Thurgood Marshall College Fund (TMCF). ResumePro is not affiliated with, endorsed by, or sponsored by TMCF. Any integration or redistribution of TMCF-branded materials will be subject to appropriate authorization.

## Author

**Elicia A. Bryant**
