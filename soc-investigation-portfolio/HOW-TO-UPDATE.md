# How to Update This Portfolio

Use this guide whenever you complete another SOC investigation.

## 1. Create a new investigation folder

Inside `investigations/`, create a folder with a short, descriptive name. For example:

```text
investigations/
└── SOC326-suspicious-login/
    └── README.md
```

Replace the example ID and name with the actual case details. Do not use placeholder IDs in your published portfolio.

## 2. Add the report

Create a `README.md` inside the new investigation folder. Use the SOC325 report as a starting point, but update every detail to match the new case.

Suggested sections:

1. Alert Information
2. Alert Summary
3. Investigation Findings
4. Observables
5. Validation Checklist
6. Analysis
7. Assessment and Verdict
8. Recommended Actions

Adapt the sections when needed. Clearly distinguish what you observed, what you personally verified, and what you recommend. Do not claim to have completed checks you did not perform.

## 3. Include evidence images (optional)

You do not need a separate `screenshots/` folder if your supporting report already contains the relevant images. Keep the GitHub Markdown report focused on the investigation findings and describe the evidence in text.

If you want images to display directly in the GitHub report, add them to the investigation folder (or a subfolder) and reference them with a relative Markdown image path. Only include screenshots you are permitted to share, and redact credentials, tokens, personal information, and other sensitive material.

## 4. Update the main README

Open the top-level `README.md` and add a row to the **Investigations** table. Example only:

```markdown
| [SOC326 — Suspicious Login](investigations/SOC326-suspicious-login/README.md) | Brief summary of the evidence reviewed. | True Positive |
```

Use the actual investigation title, folder path, summary, and verdict. Do not copy the example verdict automatically.

## 5. Upload to GitHub using the website

1. Create a new GitHub repository named `soc-investigation-portfolio`.
2. Download and extract this ZIP file on your computer.
3. Open the new repository and choose **Add file → Upload files**.
4. Upload the extracted files and folders, preserving their directory structure.
5. Enter a commit message, such as `Add SOC investigation portfolio`.
6. Commit the changes.

For future cases, upload the new investigation folder and the updated top-level `README.md`. If browser upload does not preserve folders as expected, create the folders in the GitHub interface or use GitHub Desktop.

## 6. Before publishing

- [ ] The alert details and timestamps match the source evidence.
- [ ] Findings are supported by evidence.
- [ ] The verdict matches the training exercise criteria.
- [ ] Any published screenshots are relevant, readable, and appropriately redacted.
- [ ] Sensitive information has been redacted.
- [ ] The main README links to the new report.
- [ ] No checks or actions are claimed unless actually performed.
