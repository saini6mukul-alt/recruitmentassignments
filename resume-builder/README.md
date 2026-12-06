# Resume Builder & LinkedIn Optimization Kit

A sellable kit of **ATS-friendly master resume templates** and **matching LinkedIn optimization guides** for five fields. Each field has a resume that prints cleanly to PDF from any browser, a Markdown copy of the same resume (for Word/Google Docs or quick edits), and a LinkedIn guide with headline formulas, an About template, skills keywords and a Featured-section checklist.

## Folder Layout

```text
resume-builder/
├── README.md                  ← this file
├── index.html                 ← open in a browser to browse every template
├── assets/
│   └── resume.css             ← one shared, print-ready stylesheet for all resumes
└── fields/
    ├── software-it/
    │   ├── resume.html        ← fill, then print to PDF
    │   ├── resume.md          ← same content in Markdown
    │   └── linkedin-guide.md  ← headline, About, skills, Featured
    ├── sales-marketing/       (same three files)
    ├── finance-accounting/    (same three files)
    ├── hr-recruitment/        (same three files)
    └── freshers/              (same three files; education and projects come first)
```

| Field | Best for | Section order |
|---|---|---|
| Software / IT | Developers, DevOps, QA, data engineers | Summary → Skills → Experience → Projects → Education → Certifications → Achievements |
| Sales & Marketing | BDEs, account executives, digital / performance marketers | Summary → Skills → Experience → Education → Certifications → Awards |
| Finance & Accounting | CAs, accountants, FP&A, audit and tax | Summary → Skills → Experience → Education → Certifications |
| HR & Recruitment | Recruiters, TA specialists, HR generalists, HRBPs | Summary → Skills → Experience → Education → Certifications |
| Freshers | Final-year students and graduates with 0–1 years | Summary → Education → Skills → Projects → Internships → Certifications → Activities |

## Why These Templates Pass ATS

Applicant Tracking Systems read resumes as plain text. The templates are built so nothing is lost when they do:

- **Single column**, no tables, text boxes, icons, photos, skill bars or graphics.
- **Standard headings** (*Professional Summary, Core Skills, Professional Experience, Education, Certifications*) that parsers recognise.
- **Real, selectable text** in a common font (Calibri / Arial). The PDF you print from the browser keeps the text layer.
- **Contact details in the body**, not in a page header or footer, which some parsers skip.
- **Dates in one format** (`Mon YYYY – Mon YYYY`) next to each role.
- **Keyword-rich skills section** grouped by category, so the client can mirror the job description.

## How to Fill a Template for a Client

1. **Collect the inputs.** Ask the client for their current resume, LinkedIn URL, 2–3 target job descriptions, and numbers for each role (revenue, users, %, time saved, team size, budget). A short intake form or call works well.
2. **Copy the field folder.** Duplicate `fields/<field>/` to a client folder, e.g. `clients/rahul-sharma/` (keep it outside the repo if it holds personal data), and copy `assets/` alongside so the stylesheet link still works. Or keep the folder structure and just edit a copy of `resume.html` in place.
3. **Replace every placeholder.** Everything in `[square brackets]` is a placeholder and is highlighted yellow in the browser preview. Delete bullets, sections or certifications that do not apply; never leave a placeholder in a delivered file.
4. **Tailor to the target role.** Put the 10–15 most repeated skills from the target job descriptions into *Core Skills*, the summary and the bullets, using the employer's exact wording.
5. **Write result-first bullets.** Use the pattern *Action verb + what you did + measurable result* (e.g. *Reduced month-end close from 8 to 4 days by automating reconciliations*). Aim for 3–5 bullets per recent role and 2–3 for older roles.
6. **Keep it to one page** for under ~8 years of experience and two pages maximum after that.
7. **Export the PDF.** Open `resume.html` in Chrome or Edge → `Ctrl/Cmd + P` → *Destination: Save as PDF*, *Paper size: A4*, *Margins: Default*, untick *Headers and footers*. The yellow highlights and the template note at the top do not print. For US clients, switch `@page { size: A4; }` to `size: Letter;` in `assets/resume.css`.
8. **Check the PDF.** Select all text in the PDF and paste it into a plain-text editor: if it reads in the right order, an ATS can read it too. Name the file `Firstname-Lastname-Resume.pdf`.
9. **Optimise LinkedIn.** Open `linkedin-guide.md` for the same field: write the headline from a formula, fill the About template, add and pin the skills, and work through the Featured and profile checklists. Titles, dates and numbers must match the resume.
10. **Deliver.** Send the PDF, an editable copy (Markdown pasted into Google Docs, or the HTML), and the LinkedIn text (headline, About, skills list) in one document so the client can paste it in.

## Using the Markdown Version

`resume.md` has the same content as `resume.html`. Use it when a client wants a Word or Google Docs file: paste it into a Markdown-aware editor, or convert it with Pandoc (`pandoc resume.md -o resume.docx`), then apply a simple font such as Calibri 10.5–11 pt.

## Customising the Look

All styling lives in `assets/resume.css`. To change the accent colour for a client, edit `--accent` at the top. Keep the layout single-column; adding columns, icons or tables makes the resume harder for ATS software to parse.

## Adding a New Field

Copy the closest existing field folder, rename it (e.g. `fields/operations/`), and rewrite the headline, summary, skills, bullets and LinkedIn keywords for the new field. Add a card for it in `index.html` and a row in the table above.
