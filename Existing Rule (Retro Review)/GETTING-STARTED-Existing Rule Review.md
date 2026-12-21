# Getting Started: Existing Rule Review Skill

## What the Skill Does

The skill is a set of written instructions and helper scripts for an artificial intelligence (AI) assistant. You name part of an existing state administrative code or federal Code of Federal Regulations (CFR) part (ideally under 5,000 words). The assistant reads the rules and authorizing statute, checks agency web content, guidance, and forms, scans the past five years of rulemaking records and the public record, and compares peer states or sister federal programs.

It returns a cited report that summarizes the rule, ranks reform opportunities, runs a Core Requirement Test on high-cost provisions, and identifies broken cross-references and other drafting errors. Where Python execution is available, the bundled script builds a styled Word (`.docx`) report; otherwise, the assistant returns plain Markdown. The report is a starting point for experts, not legal advice or a final set of recommendations.

## How to Install the Skill

- **Tools with Python and skill/zip support** (tested in Claude and Gemini via Antigravity): Upload `existing-rule-reform-review.zip` (or extract the folder) to an approved, compliant commercial generative AI tool.
- **Plain chat tools without Python or zip support:** Extract the zip and upload `SKILL.md`, `references/checklist.md`, and `references/report-boilerplate.md` together. The assistant will follow the same workflow and return Markdown output instead of a Word file.

## How to Use the Skill

Start a new chat and ask the AI to review a rule using the skill. For example:

> "Use the existing rule review skill on Minnesota Rules, parts 3100.5100 to 3100.5300 (dental professional development). Our priority is reducing burden on small practices. The current rule text is attached."

One run handles about 5,000 words of rule text (or roughly 60 requirements). If your request is larger, the assistant may offer narrower options for you to choose from. In testing, a run took about 10 to 15 minutes from request to report (longer if the assistant has to search extensively online). Uploading the current rule and statute directly saves usage allowance and avoids gaps when official websites block automated access.

## What the Skill Needs to Function Well (in Order of Priority)

Much of what the skill needs is available to an internet-connected AI tool, depending on how completely your jurisdiction publishes it online:

- **Relevant administrative code or CFR text, current edition (mandatory)**
- **Authorizing statute (mandatory)** — include session laws if recent amendments are not yet codified
- **State register or bulletin / Federal Register history (preferred)** — to reflect what the agency has said about the rule over the past five years
- **Agency guidance, forms, instructions, and frequently asked questions (FAQs) (preferred)** — so the assistant can check consistency across rules, forms, and web content
- **Agency data, such as license counts, processing times, and waiver logs (preferred)** — so the assistant can ground recommendations in actual volume and performance

## Your Responsibilities

It is your responsibility to ensure compliance with relevant laws and organizational policies when using this tool. Take care before entering confidential material, such as internal enforcement records, non-public waiver logs, or confidential complaints. Remember that no AI tool is a substitute for expert review, human judgment, and accountability.

## How to Improve the Skill

You can reduce token usage and improve results by creating your own customized version of this skill. High-impact additions include:

- Official URLs for your jurisdiction's administrative code and authorizing statutes
- Links to your agency's guidance, forms, and FAQ portal
- Named comparator states or sister federal programs
- Specific regulatory reform priorities for your office
- Connection to a reliable database of legal sources

## License and Version

- **License:** Dedicated to the public domain under the Creative Commons CC0 1.0 Universal Public Domain Dedication. You may use, share, and adapt this skill for any purpose, free of charge, without asking permission or giving credit. https://creativecommons.org/publicdomain/zero/1.0/
- **Version:** Last updated by Danny Fischler on 12/21/2026.
