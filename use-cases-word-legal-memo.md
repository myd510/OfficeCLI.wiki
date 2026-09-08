### Draft a Professional Legal Contract Review Memo

> **Persona:** Legal Coordinator | **Difficulty:** Intermediate | **Tags:** `word` `create` `legal`

Generate a polished attorney memo with firm branding, structured legal analysis, and recommended actions — from a single conversation.

**Download:** [legal-contract-review-memo.docx](use-cases/word/files/legal-contract-review-memo.docx) · [legal-contract-review-memo.py](use-cases/word/files/legal-contract-review-memo.py)

![Draft a Professional Legal Contract Review Memo](use-cases/word/files/legal-contract-review-memo.png)

**See also:** [Add Paragraphs](word-paragraph-add) · [Paragraph Styles](word-style-add) · [Batch Commands](command-batch) · [Create a Document](command-create) · [Header & Footer](word-header-footer-add)

---

**User:**
> I need to draft a contract review memo for our partner at Drayfield Technologies — it's from our firm, Hargrove & Winslett LLP. Patricia Malone is the reviewing attorney. Make it look like a real law firm memo — classic serif font, navy headings, a thin rule under the letterhead, the whole deal.
> 
> The memo should cover three red flags we found in a vendor software agreement: the liability cap is only 3 months of fees (way too low for mission-critical SaaS), the IP ownership clause is vague on derivative works from client data, and the auto-renewal has a 90-day notice window with no grace period. Include an executive summary, a section breaking down each issue, recommended actions for each, and a conclusion urging them not to sign until it's revised. Add the standard TO/FROM/DATE/RE header block after the firm name.

**Agent** creates the document with firm branding, structured sections, and professional styling:

<details>
<summary>Show commands (65 commands)</summary>

```bash
officecli create legal-contract-review-memo.docx
officecli set legal-contract-review-memo.docx '/' \
  --prop title="Contract Review Memo - Vendor Software Agreement" \
  --prop author="Patricia Malone" \
  --prop defaultFont=Georgia \
  --prop marginTop=1440 \
  --prop marginBottom=1440 \
  --prop marginLeft=1440 \
  --prop marginRight=1296
officecli add legal-contract-review-memo.docx '/styles' --type style \
  --prop id=FirmName \
  --prop name=FirmName \
  --prop type=paragraph \
  --prop font=Georgia \
  --prop size=28 \
  --prop bold=true \
  --prop color=1B2A4A \
  --prop alignment=center \
  --prop spaceAfter=0 \
  --prop spaceBefore=0
officecli add legal-contract-review-memo.docx '/styles' --type style \
  --prop id=MemoHeading \
  --prop name=MemoHeading \
  --prop type=paragraph \
  --prop font=Georgia \
  --prop size=13 \
  --prop bold=true \
  --prop color=1B2A4A \
  --prop spaceBefore=200 \
  --prop spaceAfter=80
officecli add legal-contract-review-memo.docx '/styles' --type style \
  --prop id=MemoBody \
  --prop name=MemoBody \
  --prop type=paragraph \
  --prop font=Georgia \
  --prop size=11 \
  --prop color=1A1A1A \
  --prop spaceBefore=0 \
  --prop spaceAfter=120
officecli add legal-contract-review-memo.docx '/styles' --type style \
  --prop id=MemoHeaderField \
  --prop name=MemoHeaderField \
  --prop type=paragraph \
  --prop font=Georgia \
  --prop size=11 \
  --prop color=222222 \
  --prop spaceBefore=0 \
  --prop spaceAfter=40
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop text="HARGROVE & WINSLETT LLP" --prop style=FirmName
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text="Attorneys at Law" \
  --prop font=Georgia \
  --prop size=11 \
  --prop italic=true \
  --prop color=4A5568 \
  --prop alignment=center \
  --prop spaceAfter=80 \
  --prop spaceBefore=0
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=4 \
  --prop spaceAfter=0 \
  --prop spaceBefore=0 \
  --prop pbdr.bottom=single;6;1B2A4A;1
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=4 \
  --prop spaceAfter=60 \
  --prop spaceBefore=0
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop style=MemoHeaderField
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop style=MemoHeaderField
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop style=MemoHeaderField
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop style=MemoHeaderField
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=4 \
  --prop spaceAfter=0 \
  --prop spaceBefore=100 \
  --prop pbdr.bottom=single;2;B0B8C8;1
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=6 \
  --prop spaceAfter=120 \
  --prop spaceBefore=0
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop style=MemoHeading --prop text="I. EXECUTIVE SUMMARY"
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="We have completed our review of the proposed Vendor Software Agreement (the "Agreement") submitted for execution by Drayfield Technologies. Our review has identified three material issues that present significant legal and commercial risk to your organization and that must be addressed prior to execution." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="We strongly advise against executing the Agreement in its current form. The concerns identified herein are not minor drafting preferences; they represent substantive provisions that could expose Drayfield Technologies to material financial liability and intellectual property risk. Negotiation of revised terms is warranted before proceeding." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=4 \
  --prop spaceAfter=0 \
  --prop spaceBefore=60 \
  --prop pbdr.bottom=single;2;B0B8C8;1
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=6 \
  --prop spaceAfter=80 \
  --prop spaceBefore=0
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop style=MemoHeading --prop text="II. KEY ISSUES IDENTIFIED"
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoHeading \
  --prop text="Issue 1 — Limitation of Liability" \
  --prop bold=true \
  --prop size=11 \
  --prop color=2C3E6B \
  --prop spaceBefore=120 \
  --prop spaceAfter=60
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="The Agreement's Limitation of Liability clause caps the vendor's aggregate damages exposure at three (3) months of fees paid by the client. For a mission-critical SaaS product on which Drayfield Technologies' core operations depend, this ceiling is wholly inadequate. In the event of a material service failure, data breach, or prolonged outage, the recoverable damages would bear no reasonable relationship to the actual losses suffered." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Market-standard provisions for mission-critical SaaS arrangements typically provide a liability cap of twelve (12) months of fees, with carve-outs for gross negligence, willful misconduct, and breaches of confidentiality." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoHeading \
  --prop text="Issue 2 — Intellectual Property Ownership" \
  --prop bold=true \
  --prop size=11 \
  --prop color=2C3E6B \
  --prop spaceBefore=120 \
  --prop spaceAfter=60
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="The IP Ownership clause fails to adequately address the ownership of derivative works, models, or outputs that are generated through processing of client data. As currently drafted, the clause is ambiguous as to whether the vendor may claim rights in derivative intellectual property arising from analysis of, or learning from, Drayfield Technologies' proprietary data." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="This ambiguity presents a significant risk that the vendor could assert ownership interests in outputs or improvements derived from your confidential information. The clause requires revision to expressly vest all such derivative works in Drayfield Technologies." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoHeading \
  --prop text="Issue 3 — Auto-Renewal and Notice Window" \
  --prop bold=true \
  --prop size=11 \
  --prop color=2C3E6B \
  --prop spaceBefore=120 \
  --prop spaceAfter=60
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="The auto-renewal provision requires ninety (90) days' written notice of non-renewal prior to the end of each contract term. The clause contains no grace period, no constructive notice exception, and no obligation on the vendor's part to provide advance reminder notice. This structure is highly unfavorable and creates a substantial risk of inadvertent multi-year renewals at potentially unfavorable rates." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Industry practice for commercial SaaS agreements typically calls for notice periods of thirty (30) to sixty (60) days, with a reasonable cure window and a vendor obligation to provide timely renewal reminder notices." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=4 \
  --prop spaceAfter=0 \
  --prop spaceBefore=60 \
  --prop pbdr.bottom=single;2;B0B8C8;1
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=6 \
  --prop spaceAfter=80 \
  --prop spaceBefore=0
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop style=MemoHeading --prop text="III. RECOMMENDED ACTIONS"
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="With respect to the Limitation of Liability clause:" \
  --prop bold=true \
  --prop spaceAfter=40
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Negotiate an increase in the aggregate liability cap to no less than twelve (12) months of fees paid." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=60 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Insist on express carve-outs from the cap for breaches of confidentiality, data security incidents, gross negligence, and willful misconduct." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=60 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Request inclusion of a mutual limitation clause ensuring parity of exposure between both parties." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=120 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="With respect to the Intellectual Property Ownership clause:" \
  --prop bold=true \
  --prop spaceAfter=40
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Demand insertion of an explicit provision confirming that all derivative works, trained models, or outputs generated from client data remain the exclusive property of Drayfield Technologies." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=60 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Require the vendor to provide an express covenant not to use client data for model training, product improvement, or any purpose beyond contracted service delivery." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=60 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Ensure alignment with Drayfield Technologies' existing IP policies and any applicable data processing obligations." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=120 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="With respect to the Auto-Renewal clause:" \
  --prop bold=true \
  --prop spaceAfter=40
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Negotiate the non-renewal notice period down to thirty (30) days, or at most sixty (60) days." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=60 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Require the vendor to provide written reminder notice no less than sixty (60) days prior to the non-renewal deadline as a condition precedent to auto-renewal." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=60 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Negotiate a thirty (30) day grace period following inadvertent renewal with no fee obligation for the grace period term." \
  --prop listStyle=bullet \
  --prop font=Georgia \
  --prop size=11 \
  --prop spaceAfter=120 \
  --prop leftIndent=360
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=4 \
  --prop spaceAfter=0 \
  --prop spaceBefore=60 \
  --prop pbdr.bottom=single;2;B0B8C8;1
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=6 \
  --prop spaceAfter=80 \
  --prop spaceBefore=0
officecli add legal-contract-review-memo.docx '/body' --type paragraph --prop style=MemoHeading --prop text="IV. CONCLUSION"
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Based on our review, we advise Drayfield Technologies not to execute the Agreement in its current form. The three issues identified above represent substantive deficiencies in the contract terms that could expose the company to disproportionate financial liability, unintended loss of intellectual property rights, and unwanted automatic multi-year renewals." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="We recommend that Drayfield Technologies request a revised draft from the vendor incorporating the negotiated changes outlined herein. We are available to assist with drafting proposed redlines and to conduct further negotiations on your behalf as needed. Please do not hesitate to contact this office at your earliest convenience." \
  --prop lineSpacing=276
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=6 \
  --prop spaceAfter=40 \
  --prop spaceBefore=160
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Respectfully submitted," \
  --prop spaceAfter=40
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop text= \
  --prop font=Georgia \
  --prop size=6 \
  --prop spaceAfter=40
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Patricia Malone" \
  --prop bold=true \
  --prop spaceAfter=0
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text="Partner, Hargrove & Winslett LLP" \
  --prop spaceAfter=0
officecli add legal-contract-review-memo.docx '/body' --type paragraph \
  --prop style=MemoBody \
  --prop text=pmalone@hargrove-winslett.com \
  --prop italic=true \
  --prop spaceAfter=0
officecli add legal-contract-review-memo.docx '/body/p[5]' --type run \
  --prop text="TO: " \
  --prop font=Georgia \
  --prop size=11 \
  --prop bold=true \
  --prop color=1B2A4A
officecli add legal-contract-review-memo.docx '/body/p[5]' --type run \
  --prop text="Drayfield Technologies" \
  --prop font=Georgia \
  --prop size=11 \
  --prop bold=false \
  --prop color=1A1A1A
officecli add legal-contract-review-memo.docx '/body/p[6]' --type run \
  --prop text="FROM: " \
  --prop font=Georgia \
  --prop size=11 \
  --prop bold=true \
  --prop color=1B2A4A
officecli add legal-contract-review-memo.docx '/body/p[6]' --type run \
  --prop text="Patricia Malone, Partner" \
  --prop font=Georgia \
  --prop size=11 \
  --prop bold=false \
  --prop color=1A1A1A
officecli add legal-contract-review-memo.docx '/body/p[7]' --type run \
  --prop text="DATE: " \
  --prop font=Georgia \
  --prop size=11 \
  --prop bold=true \
  --prop color=1B2A4A
officecli add legal-contract-review-memo.docx '/body/p[7]' --type run \
  --prop text="April 5, 2026" \
  --prop font=Georgia \
  --prop size=11 \
  --prop bold=false \
  --prop color=1A1A1A
officecli add legal-contract-review-memo.docx '/body/p[8]' --type run \
  --prop text="RE: " \
  --prop font=Georgia \
  --prop size=11 \
  --prop bold=true \
  --prop color=1B2A4A
officecli add legal-contract-review-memo.docx '/body/p[8]' --type run \
  --prop text="Review of Vendor Software Agreement — Pre-Execution Analysis" \
  --prop font=Georgia \
  --prop size=11 \
  --prop bold=false \
  --prop color=1A1A1A
```

</details>

---
*Based on OfficeCLI v1.0.34*
