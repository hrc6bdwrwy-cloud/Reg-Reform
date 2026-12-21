# Getting Started: Proposed Rule Burden Review Skill

## What the Skill Does

The skill is a set of written instructions and helper scripts for an artificial intelligence (AI) assistant. You supply a proposed rule, draft rule, or final-omitted rulemaking (state or federal; ideally under 5,000 words of rule text). The assistant recovers the changes against the current rule baseline, checks the authorizing statute and the agency's required statements (such as economic impact, paperwork, federalism, or regulatory flexibility), scans agency guidance and the public record, and compares peer states or sister federal programs.

It returns a cited report that summarizes the changes, ranks reform opportunities, runs a Core Requirement Test on high-cost provisions, drafts illustrative revision text (and comment text when a comment period is open), and flags drafting, cross-reference, and arithmetic errors. Where Python execution is available, bundled scripts handle document extraction, quality checks, and styled Word (`.docx`) report assembly; otherwise, the assistant returns plain Markdown. The report is a starting point for experts, not legal advice or a final set of recommendations.

## How to Install the Skill

- **Tools with Python and skill/zip support** (tested in Claude and Gemini via Antigravity): Upload `proposed-rule-reform-review-v3-updated.zip` (or extract the folder) to an approved, compliant commercial generative AI tool.
- **Plain chat tools without Python or zip support:** Extract the zip and upload `SKILL.md`, `references/checklist.md`, and `references/report-boilerplate.md` together. The assistant will follow the same workflow and return Markdown output instead of a Word file.

## How to Use the Skill

Start a new chat, attach the proposed or draft rule (`.docx`, born-digital `.pdf`, or a Federal Register URL), and ask the AI to review it using the skill. For example:

> "Use the proposed rule review skill on the attached draft amendment to 49 Pa. Code Chapter 7. Comments are due January 30, 2027. Our priority is reducing paperwork and transition burdens on small businesses."

One run handles about 5,000 words of proposed rule text (or roughly 60 requirements). If your proposal is larger, the assistant may offer narrower options for you to choose from. In testing, a run took about 10 to 15 minutes from request to report (longer for proposals with lengthy impact analyses or heavy online research). Uploading the proposal, baseline rule, and any separate regulatory impact analysis PDF directly saves usage allowance and avoids gaps when websites block automated access.

## What the Skill Needs to Function Well (in Order of Priority)

Much of what the skill needs is available to an internet-connected AI tool, depending on how completely the agency publishes it online:

- **The proposed or draft rule text, preserving tracked changes, underline, or strikeout (mandatory)** — Federal Register XML/URLs, `.docx`, or born-digital `.pdf` work best; if providing a clean draft, also upload the current baseline for comparison
- **Current codified baseline text and authorizing statute (mandatory)** — upload directly if official websites block automated fetches
- **Regulatory Impact Analysis (RIA), Paperwork Reduction Act exhibits, or fiscal note (strongly preferred)** — including any tables published as images or separate PDFs
- **Agency guidance, forms, instructions, and frequently asked questions (FAQs) (preferred)** — so the assistant can check consistency across rules, forms, and web content
- **Agency data, prior rulemakings, and public studies or audits (preferred)** — to test assumptions and evaluate alternatives

## Your Responsibilities

It is your responsibility to ensure compliance with relevant laws and organizational policies when using this tool. Take care before entering confidential material, such as unreleased pre-decisional drafts, deliberative memos, or internal data. Remember that no AI tool is a substitute for expert review, human judgment, and accountability.

## How to Improve the Skill

You can reduce token usage and improve results by creating your own customized version of this skill. High-impact additions include:

- Official URLs for your jurisdiction's administrative code, statutes, and state register or bulletin
- A short summary of your jurisdiction's Administrative Procedure Act (core required statements and notice-and-comment timelines)
- Named comparator states or sister federal programs
- Specific regulatory reform priorities or review thresholds (word limit, page limit, comment length)
- Connection to a reliable database of legal sources

## License and Version

- **License:** Dedicated to the public domain under the Creative Commons CC0 1.0 Universal Public Domain Dedication. You may use, share, and adapt this skill for any purpose, free of charge, without asking permission or giving credit. https://creativecommons.org/publicdomain/zero/1.0/
- **Version:** Last updated by Danny Fischler on 12/21/2026.
