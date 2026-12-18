---
name: state-regulatory-reform-review
description: Review a user-named portion of any U.S. state's administrative code and produce a cited reform memo with requirement tables, burden ratings, cross-state comparisons, a burden-reduction checklist, and scored reform opportunities.
---

# State regulatory reform review

This skill reviews a discrete portion of a U.S. state's administrative code and produces a reform memo. The memo is a starting point for human experts. It is not legal advice and not a final recommendation.

The skill works the same way for every state. Do not assume any state's numbering, labels, publisher, or rulemaking procedure. Learn them from the state's own official sources during each run, and use the state's own terms in every output.

## Ground rules (apply at every step)

1. **Facts versus inferences.** A claim about what the law says, or about a fact (a rule, statute, rulemaking record, guidance document, data point, or study finding), must rest on full text read during this run and must carry a citation and a working link. A tool's summary, a search snippet, an abstract, or a shortened page is not full text. If your tools return only a summary, try another host for the same document; if that fails, ask the user to upload it. If you still cannot read it, or cannot find it at all, drop the claim, log the gap, and name where a person could look (for example, the state's official register archive, the agency's rules office, or the state law library). You may say only that the source "could not be verified" or "record not found," with a citation to where it lives if known. You may also draw reasonable inferences, make estimates, and offer judgments, but label each as your own ("The AI infers..."), and name the verified facts it rests on. An estimate must show its arithmetic. An inference must rest only on verified facts, and it may not stand in for a fact you could have checked. Quote the operative words with a pincite whenever a finding depends on exact wording. Where the text is ambiguous, say so, quote the ambiguous words, and describe how the outcome differs under each reasonable reading.
2. **No law from memory.** Every statement about what a statute, rule, court decision, or other legal source says must come from text you retrieved and read during this run. What you remember from training may be outdated or mixed up with another state's law. Use memory only to decide where to search, never as the source for what the law says. If you cannot retrieve the text, treat the point as unknown under ground rule 1.
3. **Prefer official sources.** Use the state's official administrative code and register publisher first. Unofficial compilations are acceptable for finding text, but say so, and check the official source when you can.
4. **Check currency.** Record the "current through" or "last amended" date of every rule and statute you rely on. Note when a source may be out of date.
5. **Keep the source log from step one** (see "Source log").
6. **"No change warranted" is always a valid answer.** The goal is to find real problems, not to fill every box. For each proposed change, say what protection or benefit it would give up.
7. **Watch for bias.** Watch for confirmation bias (looking only for evidence that a rule is burdensome) and availability bias (overweighting one vivid study or anecdote).

## Output files

**The deliverable is one report, written as a Word document (.docx)** with formatted headings and real tables, so a person can read, comment on, and share it without special tools. If the environment cannot produce a Word file, use the most readable alternative it offers (for example, a shared document or a PDF), never raw Markdown. All tables go in the report's appendix.

**Working files.** While working, also save each table as its own Markdown file in a run folder (for example, `<output-folder>/<state>-<short-scope-name>/`). These are working notes for the skill, not for the reader. They keep each table intact across a long run, let later steps reread exact IDs and citations, and let the user inspect or reuse a single table. File names:

- `00-scope.md` (intake decisions and size measurement)
- `01-table1-requirements.md`
- `02-table2-legal-basis.md`
- `03-public-record-scan.md`
- `04-table3-discretionary-burden.md`
- `05-table4-cross-state.md`
- `06-checklist-review.md`
- `07-opportunities-scored.md`
- `source-log.md` (updated throughout)
- the final report, as a Word document named for the state and scope

Save the full text of the rule, the authorizing statute, and any source a top-tier finding relies on in the run folder when you first read it.

## Step 0: Scope and intake

1. **Ask what to study.** The user names the regulations in the state's own terms: a citation or citation range, an agency, a topic, or a regulated group. Ask which state if it is not clear.
2. **Get the full text.** Use the state's own labels for units of its code (for example, title, chapter, article, section, rule) in every output. If the user uploaded the text, use it, and note its source and date if known. Otherwise, retrieve the full current text of the named provisions from the state's official administrative code publisher, including any tables, appendices, or standards incorporated by reference that impose requirements, and record the "current through" date.
   - Read the complete text of every provision in scope (ground rule 1). If you cannot, stop and ask the user to upload it.
   - If you use the free online version of the code, check whether it is the official version. Many states say it is not. Record what the state says.
   - If you must rely on unofficial compilations, use your judgment to ensure a sufficiently current and accurate version. You may compare multiple online versions to confirm.
   - Agency-posted copies of the code are often out of date. Use them for context only unless their currency date is recent.
3. **Measure volume.** Report two numbers in `00-scope.md`:
   - Words of rule text (exclude headings, history notes, and editor's notes).
   - Approximate count of distinct requirements (see the definition in Step 1). A quick count is fine here; say it is approximate.
4. **Check size against the threshold.** You should not review too much text at a time. Provisional threshold: a single run handles up to about **5,000 words of rule text or about 60 distinct requirements**, whichever is reached first. This threshold is provisional and should be revised as the skill is used. Tell the user it is provisional and that it is up to the user how much text to analyze.
5. **If the scope is too large,** propose two or three narrower scopes and let the user pick. Build options from the state's own structure (for example, one unit of the code), from topic, or from regulated group. For each option give its word count and approximate requirement count. Do not start Table 1 until the user confirms their intended scope.
6. **If the scope is very small** (for example, one short section), say so, and note that the cross-state comparison may matter more than usual because the section may make sense only alongside related provisions. Note related provisions that the reader may need for context, but do not expand the scope without asking.

**Source check.** Before building any table, try to open each core source listed below. If you can read all of them in full, continue without stopping and list them in the source log. If you can't, tell the user which ones you could not read in full; a summary, excerpt or partial page counts as not read. Ask once for an upload or access, then continue, and label every finding that depends on a missing source. Scan the other sources listed, and read one in full only when a finding relies on it.

Core sources: the rule text under review and the statute that authorizes it. Scan: rulemaking documents (advance notices, proposals, final rules) on the same topic from the past five years, by this agency or another agency of the same state.

## Step 1: Table 1, every regulatory requirement

A **requirement** is any prohibition or any requirement to act (to do, file, obtain, provide, pay, keep, maintain, meet a standard, or refrain). Split compound sentences into separate requirements when they bind different people or different conduct. Definitions, purpose statements, and grants of agency authority are not requirements, but note them if a requirement depends on them.

Requirements often bind local governments, permitting boards, or agency reviewers rather than private parties. Include them. Include binding counting or calculation rules (how to compute a required quantity), because they change the burden. Note grants of discretion (for example, "the reviewer may allow fewer") under the table rather than as rows; they matter for checklist item 9.

Columns:

| ID | Citation (pincite) | Requirement (brief, plain language) | Type | Who is affected |
|---|---|---|---|---|

- IDs are short and stable for the whole run (R-01, R-02, ...).
- "Who is affected" names the party bound and, where different, who bears the cost (for example, a local reviewer is bound, the applicant pays, and the end buyer or renter may bear the cost).
- Type: prohibition, duty to act, standard to meet, counting rule, procedural rule, record or report, or fee.
- Put a one-sentence note under the table on anything left out and why.

## Step 2: Table 2, legal basis and the rulemaking record

For each requirement:

| ID | Enabling state statute (quote and pincite) | Federal law, if any (quote and pincite) | Mandatory or discretionary? | Which aspects are mandatory | Rulemaking record on point | Notes |
|---|---|---|---|---|---|---|

How to decide mandatory versus discretionary:

- **Mandatory** means a statute (or federal law binding on the state) requires the agency to impose this specific requirement. Quote the statutory words that compel it.
- **Discretionary** means the agency chose the requirement or its specifics (numbers, frequency, form, method) under general authority.
- **Partly mandatory** is common: the statute may require the agency to regulate a subject while leaving the details to the agency. Say which aspects are which.
- If you cannot tell, say "unclear" and explain why. Do not guess.

Also check the following once for the whole scope, then note in each row which findings apply. Search separately only for a requirement with its own authorizing statute or amendment history:

- **Newer statutes.** Search the legislature's session laws for amendments enacted after the code compilation's currency date and after the rule's last amendment. Compilations often lag. Read the newest version of each statute.
- **Scope match.** Compare the rule's scope with the statute's. Flag where the rule reaches people the statute exempts, or omits something the statute requires (for example, a statutory credit or exemption not carried into the rule).
- **Cross-references.** Flag any cross-reference that appears garbled or points to the wrong place, and say what it likely should be. Verify against the official text before calling it an error.
- **Guidance and interpretations.** Collect the agency's guidance documents, forms, instructions, FAQs, and application or program web pages that relate to each requirement, and any court decisions or attorney general opinions that interpret the rule or its statute. Log each in the source log. These are the materials checklist items 1, 2, 13, 14, and 16 depend on. If none are found, say so rather than answering those items from the rule text alone. For an incentive program (a grant, loan, tax credit, rebate, or other benefit program), include the current funding notice and application form, and add to Table 1 any program terms set only there, such as award limits or matching requirements, marked as set outside the rule.
- **Pending changes and timing.** Search for activity already underway on the scope: pending rule proposals, petitions for rulemaking, bills in the legislature, and pending litigation. Also find when the rule expires or is due for any required periodic review or readoption, if the state sets such dates. Record what you find with citations. In Step 7, note any opportunity that pending activity already addresses, and use an upcoming review or readoption date as a factor in the ease score.

Rulemaking record. Search for the documents behind the requirement: the notice of proposal, the adoption notice, the agency's statement of reasons or summary, any fiscal, economic, regulatory flexibility, or small-business impact statement, and the agency's response to public comments. Look for the original adoption and for later amendments or readoptions. Limit these searches to the original rule and recent amendments (past 10 years). Quote anything on point (stated purpose, evidence, cost estimate, comments raising burden). Note when an impact statement gives no figures. Record any agency cost or benefit estimate as found, with its date and citation; Step 4 explains how to weigh it. If not found online, write "record not found" and name where a person could look. Agencies sometimes post pre-publication copies of notices with citations left blank; say so and take the citation from the code's history note.

## Step 3: Broad scan of studies and the public record

Before Table 3, search for studies and inquiries on the scope. Look for:

- **Official:** state legislative audits or program evaluations, sunset or periodic rule reviews, inspector general reports, governor's commissions or red-tape reviews, agency annual reports, federal reports (for example, Government Accountability Office reports, federal agency studies).
- **Academic:** peer-reviewed studies and working papers on the regulated activity or on this kind of rule.
- **Advocacy:** reports by trade groups, think tanks, public-interest groups, or professional associations.

Label each source by type. **Official**, **academic**, and **advocacy** are the usual labels, but use another accurate label when one fits better (for example, journalism, industry data, court record, or professional standard-setting body). Advocacy sources can be useful but must be labeled. Record every source reviewed in `03-public-record-scan.md` and in the source log, with a one-line note on what you read and its relevance (for example, "abstract only; not relied on"), even if not used later. Note which states the sources cite as examples or reformers; these are candidates for Table 4.

## Step 4: Table 3, discretionary burdens

Cover every requirement that is discretionary or partly discretionary (the discretionary part only).

| ID | Conduct restricted or required | Who bears it | Number affected per year | How often (one-time, per project, annual, etc.) | Approximate cost (time, money, forgone use) | Purpose and benefit | Cost rating | Benefit rating | Basis for ratings | Sourced or estimated |
|---|---|---|---|---|---|---|---|---|---|---|

- **Cost rating** uses ordinal bands: **low, moderate, high, severe.** No fixed dollar anchors. Ratings are for generating leads and may differ between runs.
- **Benefit rating** uses the bands **low, moderate, high,** or **unclear,** under the same evidence rules as the cost rating (ground rule 1). It rates how much the requirement actually reduces the risk named in the purpose and benefit column.
- **Basis** states what drives each rating (for example, "applies to every new home; cost per unit from [source]").
- **Sourced or estimated** says whether the cost figure comes from a cited source or is the skill's estimate. Show the arithmetic for estimates.
- **Number affected per year** is a rough count of the people, businesses, or governments that must comply each year (for example, from agency permit or license counts, census data, or industry data). Say how it was derived. The impact score in Step 7 depends on it. For an incentive program, count those eligible as well as those who apply, state the typical and maximum award, and express each application or reporting cost as a share of the typical award. A rough figure is enough. If a brief search finds no source, give a labeled order-of-magnitude estimate and log the gap.
- **Purpose and benefit** states what risk or harm the requirement addresses and how much it plausibly reduces that risk, citing the agency's stated reasons from Table 2 where they exist and any evidence found. Benefits that are hard to put in dollars also count, such as benefits to human dignity, privacy, liberty, and family life, to the environment, and to the welfare of sentient beings. Describe them in words and count them in the benefit rating. Say "not stated" when the agency gave no reason. A high cost can be justified by a large benefit.
- **Costs that are hard to put in dollars.** Like benefits, some burdens cannot fairly be expressed as money, such as costs to human dignity, privacy, liberty, and the ability to earn a living. Describe these in words in the cost column, count them in the cost rating, and say so in the basis. Never drop or downgrade a burden because no dollar figure exists.
- **Costs versus transfers.** A payment that only moves money from one party to another is a transfer, not a cost to society. A fee that covers work the agency would do anyway is an example. Count the payment itself as a transfer, and note it in the cost column without counting it toward the cost rating. But count as costs any real resources the requirement uses, including agency work it creates, and any change in behavior it causes, such as reduced supply or activity that no longer happens. When a payment both transfers money and changes behavior, as price limits and subsidies often do, count the behavioral effects as costs or benefits. A large payment relative to the value of the activity is a sign that it may deter or distort that activity. When there is evidence of that, or a reasoned inference labeled under ground rule 1, count the deterred or distorted activity toward the cost rating. Who pays and who receives belongs under checklist item 15.
- **Agency cost estimates are evidence, not answers.** Fiscal, economic, regulatory flexibility, or similar impact statements often understate or overstate costs, may count only some costs (for example, state budget costs but not compliance costs, or direct costs but not delays and forgone use), and may say "no cost" or "no impact" without analysis. For each agency estimate you use, record its date, what it counts and leaves out, its method if stated, and whether later evidence supports or contradicts it. Compare it with independent sources where they exist, and adjust old figures for inflation if you rely on them. Never treat an agency estimate as settling the question, and never dismiss it without a reason.

## Step 5: Table 4, cross-state comparison

For each requirement rated **high** or **severe** in Table 3 (or **moderate** if few are higher), compare how other states achieve the same goal. If none rate high or severe, compare the moderate-rated requirements that affect the most people, up to five.

Choose states this way, and explain each choice:

1. **Two geographically proximate states** (bordering, or the nearest comparable states).
2. **Up to two other relevant states:** states cited in the Step 3 studies or known for reform on this topic. Cite the basis for calling them relevant.

**Federal requirements.** When the rules under review are federal, compare instead with up to four programs that address similar problems: other federal programs, state or local programs, foreign programs, or an earlier version of the rule and what happened under it. Explain each choice and note the key factors that distinguish it. The purpose is to generate alternatives and to question whether there are more efficient ways to maximize net benefits, not to show that the requirement is unneeded. Use the State column for the jurisdiction or program.

| ID | State | Citation and link | Quoted rule text | How it differs | Lower burden for the same result? | Verified from official source? |
|---|---|---|---|---|---|---|

- Quote the other state's rule. Use official sources where possible.
- Flag anything out of date or from an unofficial compilation. List a state whose rule you could not read in full only as "could not be verified" (ground rule 1).
- If a state has no comparable statewide rule (for example, it leaves the matter to local governments or does not regulate on this topic), say so and cite that.
- **Outcomes.** Briefly summarize any outcome data you encountered for each jurisdiction. You need not search each jurisdiction for it. If you found none, write "outcomes not compared" in "Lower burden for the same result?" rather than assuming the same result.

## Step 6: Checklist review (every requirement)

Run every requirement from Table 1 through the 19 items below. "The requirement" means the single requirement under review. For each item, answer: **Yes, issue found / No issue / Not applicable / Can't tell (data needed)**, with a one-line reason and a citation. For every "Yes," also state **what protection or benefit a change would give up.** Requirements that share a citation, the party bound, and a purpose may be reviewed together as one row. List every ID in the row, and split the row if any item's answer differs.

1. **Current?** Are the regulation, agency guidance, web content, and forms up to date? Look for problems such as dead cross-references and obsolete processes.
2. **Consistent?** Do the regulation, guidance, web content, and forms agree with one another and with the governing statute? Does guidance impose requirements the rule does not?
3. **Still needed?** Does the problem the requirement addresses still exist? Is there evidence of the risk today?
4. **Overlap?** Does the requirement duplicate or exceed a federal rule, another state agency's rule, or local rules on the same subject? Do state and local governments review the same or very similar things? If it exceeds a federal rule, did the agency state a reason?
5. **Outdated standards?** Does the requirement adopt an outdated edition of an outside code or standard? Has technology likely evolved beyond a specific standard?
6. **Fewer steps?** Could steps be combined, run at the same time, or rely on another agency's related decision or the agency's own earlier decision? Could the state rely on, or generally defer to, all or part of a local review already done, or replace separate state and local reviews with one shared review?
7. **Timelines and agency accountability.** Is there a deadline for agency action? Automatic approval if the deadline is missed? Required escalation to a supervisor or director when a deadline passes? Is the agency bound to its earlier decisions so settled issues are not reopened? Is there a deadline to decide whether an application is complete, with all deficiencies listed in one notice? A fee refund on a missed deadline? Could self-certification or qualified third-party review serve as an alternative?
8. **Performance standard instead of design standard?** Could the requirement prescribe the required outcome to achieve rather than prescribe the method?
9. **Flexibility.** Are there waivers, equivalent alternatives, or exceptions? Are they workable?
10. **Waivers into rules.** Are waivers or exceptions routinely granted, such that they should become a general rule or general permit? Note the data needed to tell.
11. **Agency handoffs.** Could handoffs between offices or agencies be faster or clearer?
12. **Frequency and duration.** Could renewals, inspections, or reports be less frequent? Could license or permit terms be longer?
13. **Collect once.** Does the requirement ask for information the agency or another agency already has?
14. **Technology.** Would online filing, automated completeness checks, or similar tools help? Note the data needed to tell.
15. **Distributional effects.** Who bears the costs, and who gets the benefits? For an incentive program, who is eligible but does not apply, and do features such as matching funds, payment after purchase, short deadlines, or paperwork screen out some groups? Does the requirement fall harder on some groups relative to the risk (or, for an incentive program, the award), such as small businesses, lower-income people, nonprofits, or rural applicants? Does it tilt choices between employing people and using machines or software? Examples are per-employee fees or reporting, staffing rules that only people can meet or that only technology can meet, and credits limited to capital or technology spending. Could narrower scope, tiering, or neutral design help?
16. **Clearer guidance.** Would clearer guidance help people comply?
17. **Proportionate enforcement.** Is the penalty or consequence proportionate, and is there a chance to fix the problem first?
18. **State-local fit.** Does state law let local rules add burden on this subject? Could the state set a ceiling, preempt, offer a model ordinance, or let local governments rely on state review?
19. **Results.** Does the agency measure whether the rules achieve their purpose? Is there a duty to evaluate or report results? For an incentive program, also ask what each result costs and whether the program pays for activity that would have happened anyway. Answer once for the rules under review rather than for each requirement, and note the data needed to tell.

Answer items 4, 6, and 18 from the state statute and rule text. Read actual local ordinances only when a Step 3 source documents local variation. If how local rules work in practice matters but is unknown, consider it for the key open questions.

Many items will be "not applicable" for many requirements; that is expected. Group the output by requirement. For each requirement, list only the items answered Yes or Can't tell, and state that all others were No issue or Not applicable. Add a short roll-up listing every "Yes" across all requirements.

## Step 7: Reform opportunities and scoring

Build opportunities from Table 4 findings and checklist "Yes" answers. One opportunity may cover several requirements. Do not score items that need no policy choice (the kinds listed in Step 8(d)); list them only in section (d).

For each opportunity:

- **What would change** (plain language, specific).
- **Requirements affected** (IDs).
- **Evidence** (citations to Tables 2 to 4, the checklist, and Step 3 sources).
- **What it would give up** (the protection or benefit at stake, and who loses it). When a rulemaking record exists, address the agency's own stated reasons for the requirement from that record, and say whether the evidence found supports them. Ask: would this change likely reduce benefits by more than it reduces costs? If so, or if that is unclear, say so and consider lowering the recommendation's confidence score.
- **Path to change:** agency rulemaking (name the state's procedure in its own terms), guidance only, or legislation. Cite the statute that controls. If the idea comes from another state's rule, check whether this state's statute allows it; if not, the path is legislation.

Score each 1 to 5 on:

- **Confidence** that there is a real problem.
- **Impact** of a fix (how much burden it removes, for how many people).
- **Ease** of a fix, where **5 = easiest.** Consider every factor that matters. Examples include controversy (who wins and who loses), procedural burden (such as notice-and-comment rulemaking or the need for legislation), cost to the agency or other governments, need for new data, staff, or technology, federal approval, coordination with other agencies, and timing (for example, an upcoming required review or readoption that offers a natural vehicle for the change). **Name the factor or factors that drive the score.**

There are no fixed anchors. Scores are for generating leads and may drift between runs. Give a one-line reason for each score.

**Tiers and order:**

- **Top tier:** confidence 4 or higher, or impact 4 or higher.
- **Other:** everything else.
- Within each tier, sort by confidence plus impact, highest first. Ease breaks ties.
- Flag any opportunity with impact 4 or higher and confidence 2 or lower as **"verify first."**

**Targeted check before finalizing.** For each top-tier opportunity, run a targeted search for studies or evidence that support it **or undercut it.** Report both. Adjust the scores if the evidence warrants and say what changed.

## Step 8: The memo

The report (a Word document; see "Output files"). The main report is no more than 20 pages (roughly 8,000 words). Order:

**(a) How to Use This Report.** Use this text verbatim, filling in the bracketed items: the page count of the primary report, and the date through which the rules were reviewed (the "current through" date of the text used).

> **How to Use This Report**
> - This document includes a primary report ([x] pages) and supporting appendices. Begin with the primary report.
> - This report describes ideas for reforming regulations that the person who requested this review identified.
> - The AI reviewed the rules as of [date]. Later changes are not reflected.
> - An AI system generated this report. The report may contain errors in legal readings, cost estimates, and scores, so experts in the relevant law, policy, and subject matter should check those findings before anyone relies on them. The report is a starting point for review, not a final analysis or legal advice.
> - The AI worked only from written sources. People with direct experience of these rules may have better reform ideas and are best placed to judge these.
> - The report focuses on the costs and burdens of the rules. It notes the rules' stated purposes and what each change would give up, but it does not fully assess their benefits. Weighing those benefits is the reviewer's responsibility.
> - Scores rank leads within this report. They are not comparable across reports.

**(b) Summary of the regulations.** Up to seven bulleted sentences, in plain language, describing what the regulations under review require and of whom. Cite each bullet.

**(c) Prioritized reform recommendations.** Top tier first, in the order set in Step 7. For each: a short heading that states the change; one paragraph on the problem and the evidence; one paragraph on the fix, the path to change, and what it gives up; the three scores with one-line reasons; any "verify first" flag; and, where feasible, illustrative rule text. Then list the other-tier opportunities briefly.

**Illustrative rule text (only where feasible).** Include it for a top-tier recommendation only when the change is a discrete edit to existing wording, such as changing a number, deadline, or frequency; deleting a clause; or adding a short exemption, deadline, or alternative. Quote only the sentence or clause that changes, show the new wording, and keep it under about 75 words. Skip it when the change would require restructuring a provision, designing a new program, or legislation whose terms are open. Label it "Illustrative only; needs review by agency counsel."

**Key open questions.** End the recommendations section with no more than five questions, and fewer if fewer matter. Choose only questions whose answers could move a top-tier recommendation's confidence or impact score by at least one point, or could remove a "verify first" flag. Rank them by how much the answer could change, starting with the recommendation that has the highest impact score. For each question, write one sentence that names the question, the recommendation it affects, and the record or people who could answer it. When a top-tier recommendation rests on a requirement whose benefit rating is unclear, include that as a question. Word each question neutrally, so the answer could weaken the recommendation as easily as strengthen it.

**(d) Minor technical errors to fix.** The last section of the main report. List errors that could be fixed without a policy choice, such as dead, garbled, or wrong cross-references; references to repealed or renumbered provisions; outdated agency, office, or form names; typographical errors that change meaning; and conflicts between the rule and agency web content or forms. For each, give the citation, the error (quoted), the likely correction, and whether it was verified against the official text. Say "None found" if there are none. Collect these from Step 0 on (especially Table 2 notes and checklist items 1 and 2), and list them here even when they are not reform opportunities.

**Appendix introduction.** Open the appendix with this text. Replace the bracketed placeholder with the name and version of the AI model that ran the review:

> **About these appendices.** The appendices record the work behind the recommendations in the main report. They serve as a reference, and readers do not need to review them in full. Readers can use them to check a particular finding, to trace a recommendation back to its sources, or to reuse a table.
>
> **How this review was done.** An AI model, [name and version of the AI model that ran the review], carried out this review. The AI followed the same steps for every set of rules:
>
> 1. **Inventory.** The AI listed every requirement in the rules under review (Table 1, Appendix B).
> 2. **Legal basis.** For each requirement, the AI identified the authorizing statute. The AI noted whether the statute requires the rule or leaves the choice to the agency, and what the rulemaking record says (Table 2, Appendix C).
> 3. **Public record.** The AI searched for studies, audits, and reports on the topic (Appendix D).
> 4. **Burdens.** The AI described and rated the costs of the requirements the agency chose to impose, including costs that are hard to put in dollars, and rated how much each requirement reduces the risk it addresses (Table 3, Appendix E).
> 5. **Comparison.** For the most burdensome requirements, the AI compared the rules of neighboring and other relevant states (Table 4, Appendix F).
> 6. **Checklist.** The AI ran every requirement through a burden-reduction checklist, which includes how state and local rules fit together (Appendix G).
> 7. **Scoring.** The AI turned the findings into reform opportunities. The AI scored each one from 1 to 5 on its confidence that a problem exists, the impact of a fix, and the ease of a fix.
> 8. **Checks.** The AI checked the report for plain language and accuracy. In a separate pass, the AI reread the sources behind the summary and the top recommendations.
>
> The AI based every statement of law or fact on text the AI read in full during the review, and labeled its own inferences and estimates as such. The source log (Appendix H) lists the sources the AI used and the gaps the AI could not fill.

**Appendix** (does not count toward the 20 pages):

- A. Scope and size measurement
- B. Table 1
- C. Table 2
- D. Public record scan
- E. Table 3
- F. Table 4
- G. Checklist results
- H. Source log, in three parts:
  - (i) **Sources relied on:** citation, link, source type, and which findings it supports.
  - (ii) **Studies and inquiries reviewed:** link and a one-line note on what was read and its relevance, even if not used.
  - (iii) **Gaps:** what was sought but not found or not accessible, and sources a careful reviewer would check that the skill could not (for example, agency waiver or variance logs, permit processing data, staff interviews, regulated-party interviews, paid legal databases, physical register archives).

## Source log

Keep `source-log.md` from Step 0 on. One row per source:

| # | Citation | Link | Source type | Accessed (date) | Current through (if stated) | Used for (step and IDs) | Notes |
|---|---|---|---|---|---|---|---|

For statutes, rules, and register notices, the source type is "official" when it comes from the state's official publisher, legislature, court, or agency, and "unofficial compilation" otherwise. The official, academic, and advocacy labels apply to studies and reports.

Keep a separate "Gaps" list in the same file as you go: each thing sought but not found, where you looked, and where a person could look.

## Plain-language self-checks (run on the memo and on every table's notes)

Before finishing, check the draft against each item and revise:

1. A non-expert can understand each paragraph in context.
2. Every paragraph opens with a topic sentence that states a claim, not a citation.
3. No AI shorthand: no arrows, no slash shorthand (write "and" or "or"), no unexplained abbreviations.
4. Every acronym is defined on first use **in each major section** (each main-report section and each appendix), not in every subsection.
5. No unclear referents. Every "it," "they," "this," or "that" has an obvious antecedent; when in doubt, name the subject.
6. Short sentences. Split any sentence over about 25 words unless splitting hurts clarity.
7. Active voice. Name who acts and who is affected. Write "The agency must approve the permit within 30 days," not "The permit must be approved within 30 days." Write "The rule requires landlords to file a report," not "A report is required." Use passive voice only when the actor is unknown or does not matter.

Report in the run folder that the self-checks were run, and list anything you could not fix.

## Final step: accuracy check (run after all edits, including the plain-language revisions)

Run this check last, because shortening or rewording a sentence can change what it claims. Work through the main report sentence by sentence, then the appendix notes.

1. **Every statement of law or fact matches a source read in full** (ground rule 1). Check the saved text or working files, reopening a source online only if it was not saved, and confirm the source says what the report says, including "must" versus "may," "all" versus "some," dates, and who is bound. Confirm that inferences and estimates are labeled. Remove or rewrite anything that fails.
2. **Quotes match.** Each quote matches the source word for word (by script where the source text is saved), with the right pincite.
3. **Numbers recompute.** Recompute every count, total, percentage, and conversion, and confirm each input appears in its cited source or in Table 3's arithmetic.
4. **Report matches appendix.** Requirement IDs, scores, tiers, counts, and recommendation numbers in the main report match the appendix tables and working files.
5. **Links work.** Each link leads to the source described. Record any link that could not be opened from this environment.
6. **Independent check of key claims.** Have a fresh reviewer check only the claims that matter most: the summary bullets and the evidence behind each top-tier recommendation. If you can start a sub-agent, give it those claims with their citations and links, but not your notes or reasoning. Ask it to reread each cited source in full and report each claim as supported, partly supported, or not supported, quoting the source text. If you cannot start a sub-agent, do this yourself as a separate pass, rereading each source before looking at your own notes. Fix or remove each claim that is not fully supported.

Record the results in the run folder's self-check file: how many items you checked, what you fixed, and anything you could not confirm. Remove or rewrite any finding you could not confirm, and list the gap in the source log.

## Tools and access

- Use web search and page fetching to find rule text, statutes, register notices, studies, and other states' rules. When a site blocks automated access, follow ground rule 1 and log the block as a gap.
- Do not invent URLs. Every link must be one you actually retrieved or that a search result returned.
- If paid legal databases or physical archives would be needed, say so in the gaps list rather than guessing.

## Adapting this skill

An adopter may change these settings without altering the rest of the skill:

- **Size threshold** (Step 0, item 4): about 5,000 words or 60 requirements per run.
- **Page limit** (Step 8): 20 pages, roughly 8,000 words, for the main report.
- **Comparison-state rule** (Step 5): two nearby states plus up to two others.
- **How to Use This Report** text (Step 8(a)).
- **Appendix introduction** (Step 8, before the appendix list).

For larger, state-specific tunings, such as a source map, agency data, and fixed comparison states and priorities, see the state-adoption enhancements list (`state-adoption-enhancements.md`), a separate document that is not part of this skill. If the user supplies a state reference file built from that list, read it at Step 0, and say in the report which settings it changed.
