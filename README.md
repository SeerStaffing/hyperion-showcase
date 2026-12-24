<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/hyperion-lockup-light.svg">
    <img src="assets/hyperion-lockup.svg" width="440" alt="Hyperion, by Seer Staffing">
  </picture>
</p>

<h3 align="center">Tax returns, automated end to end. Signed by a professional.</h3>

Hyperion is the platform behind [TaxHound](https://taxhound.org), an individual tax-preparation service for New England. It's built to do the whole job of preparing a return, from the documents a client uploads to a finished return ready to sign. A CPA or enrolled agent makes the final call.

How it does that is private. This page covers how every change is tested and shipped, and the rules the platform has to meet.

> **Status: pre-launch.** No customers and no filed returns yet. The first clients are planned for the 2028 filing season.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SeerStaffing/SeerStaffing/stats/hyperion-dark.svg">
  <img src="https://raw.githubusercontent.com/SeerStaffing/SeerStaffing/stats/hyperion-light.svg" width="100%" alt="Totals from the private Hyperion repository: commits, merged pull requests, automated tests and CI pipeline runs, with a chart of test growth since August 2026">
</picture>
</p>

## How every change ships

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="100%" alt="Pull request, then six required checks, then approval, then automatic deployment. The checks are code quality, automated tests, regression tests, vulnerability scan, locked versions and a full web build.">
</picture>
</p>

I work in healthcare infrastructure, where nothing changes without approval and a record. Hyperion runs on the same discipline, automated with CI/CD. It has already stopped more than 120 failing builds before they reached the main branch.

- **The main branch is locked.** The only way in is a pull request that passes every required check. That applies to me and to the AI coding agents I build with.
- **Security is part of the build.** Key dependencies are locked to exact, verified versions, and every change is scanned for known vulnerabilities. Any exception needs my approval and a tracking issue.
- **Merging deploys.** The public TaxHound site goes live from the main branch automatically, and other branches get their own preview first.
- **The pipeline has limited access.** Its jobs can read the code but not change it, and no deployment credentials are stored in GitHub.

## Four gates before a return is filed

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/gates-dark.svg">
  <img src="assets/gates-light.svg" width="100%" alt="The client signs consent before uploading anything. Only tax rules a professional has signed off are used. A CPA or enrolled agent checks and signs. The client sees the return before it's filed.">
</picture>
</p>

## The rules behind it

| Rule | What it asks for | What Hyperion is designed to do |
|---|---|---|
| **IRC §7216** | Preparers can't disclose or use tax return information for other purposes without consent, with limited exceptions. Breaking it can be a crime. | Ask for signed consent first. Keep taxpayer data away from outside AI and analytics services. |
| **FTC Safeguards Rule** | Tax preparers need a written security program, with access controls, encryption, multi-factor sign-in and regular testing. | Limit staff to the clients assigned to them, log who opens a document, and encrypt sensitive data. |
| **Massachusetts 201 CMR 17.00** | Anyone holding residents' personal information needs a written security program. | Meet the state and federal rules with one program, not two. |
| **Form 8867 due diligence** | Paid preparers must check and document eligibility for certain credits and for head-of-household status. | Hold the return until that record is complete. |
| **Paid preparer rules** | A paid preparer must have an IRS preparer number and sign the return. | Put a credentialed professional's review and signature before filing. |

This describes design goals. It isn't a certification or legal advice.

## The service it runs

<a href="https://taxhound.org"><img src="assets/taxhound.png" alt="The TaxHound home page: Personal taxes, handled. Even the complicated ones."></a>

## Before the first client

- [ ] A CPA or enrolled agent signs off the tax rules
- [ ] Legal counsel reviews the consent and privacy wording
- [ ] The written security plan is formally adopted
- [ ] An independent firm completes a penetration test

## Contact

[taxhound.org](https://taxhound.org) · [seerstaffing.org](https://seerstaffing.org) · [joshuaarmy@seerstaffing.org](mailto:joshuaarmy@seerstaffing.org)

<sub>© 2026 Seer Staffing. All rights reserved.</sub>
