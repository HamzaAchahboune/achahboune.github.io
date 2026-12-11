---
layout: post
title: "TISAX Explained: What It Is, Who Needs It, and What Changes with ISA2027"
date: 2026-12-11 09:00:00 +0000
author: Hamza Achahboune
categories: [cybersecurity, compliance]
tags: [TISAX, ISA2027, automotive, information-security, ISO-27001, ENX]
description: "A practical introduction to TISAX, the information security assessment standard of the automotive industry, and what the new ISA2027 catalogue means for you."
---

If you work with a German car maker, or with a supplier to one, sooner or later someone will ask you: **"Do you have TISAX?"**

This is my first post on the blog, so I want to start with a topic that sits right at the center of my work: information security in the automotive supply chain. Let's break TISAX down in plain language.

## What is TISAX?

**TISAX** stands for **Trusted Information Security Assessment Exchange**. It is an assessment and exchange mechanism created for the automotive industry and governed by the **ENX Association**. The first participants registered in 2016.

The idea is simple. Instead of every car manufacturer auditing every supplier separately, a company is assessed **once** by an approved audit provider. The result is then shared with any partner who needs it through the ENX portal. Fewer duplicate audits, one common language.

## What does TISAX actually check?

The assessment is based on a requirements catalogue called the **ISA (Information Security Assessment)**. It started as an automotive adaptation of **ISO/IEC 27001**, and it covers topics such as:

- Information security policies and organization
- Human resources and awareness
- Physical security and access control
- Identity and access management
- IT security, cryptography, and operations
- Supplier relationships and data exchange
- Compliance

On top of the core catalogue, there are extra modules depending on what you handle:

- **Prototype protection** for companies that handle unreleased vehicles, parts, or components
- **Data protection** for companies that process personal data on behalf of a customer

## Assessment objectives and levels

Your customer usually tells you what you need. In short:

- **Protection level of information:** *high* or *very high*, depending on how sensitive the information you handle is
- **Assessment level:** AL 2 (a plausibility check of your evidence) or AL 3 (a deeper check including an on-site or remote audit), where higher protection needs lead to the more rigorous level

The result is a **TISAX label**, which stays valid for up to **three years**.

## Who needs it?

Mainly:

- Automotive suppliers of every tier
- Engineering and development service providers
- IT, cloud, and consulting companies that touch automotive data
- Anyone whose customer includes TISAX in the contract

According to ENX figures quoted by BSI, more than 21,000 locations have been assessed, and more than ten OEMs require TISAX from their partners. Tier 1 suppliers are also passing the requirement down to their own suppliers, so even small companies get pulled in.

## How the process works

1. **Register** on the ENX portal and define your scope (locations, objectives)
2. **Choose** an approved TISAX audit provider
3. **Self-assess** against the ISA catalogue and close the gaps
4. **Get assessed** by the audit provider
5. **Receive your label** and share the results with your partners via the portal

The step that takes the longest is almost always step 3. Closing gaps means writing policies, collecting evidence, and changing real habits. Start early.

## What's new: ISA2027

This is the part many people have not caught up with yet.

- The new catalogue, **ISA2027**, was published on **1 July 2026**.
- It is the default catalogue for assessments **ordered from 1 January 2027**. Assessments ordered before that date can still be done against the previous version, ISA 6, for a limited transition period.
- ENX now plans to publish an updated ISA **every July**, effective the following January, and the name carries the year it applies to (ISA2028 comes next).
- The yearly release does **not** mean a yearly audit. Labels remain valid for up to three years.

Highlights of the changes:

- Clearer wording and structure across the requirements
- Updated mappings to current frameworks such as ISO/IEC 27001:2022 and NIST CSF 2.0
- Stronger expectations around **supplier and supply chain assurance** for high protection needs
- A restructured **prototype protection** section
- The data protection questionnaire is unchanged

If you already hold a TISAX label, there is nothing to do right now: it stays valid until its expiry date. If you are planning a new assessment, check which ISA version applies to the date you order it, and download the official ISA2027 and the ENX comparison document from the ENX portal.

## My practical tips

- **Scope carefully.** A smaller, well-defined scope is cheaper and faster than "the whole company".
- **Do not buy templates and call it done.** Auditors look for evidence that processes are actually lived.
- **Treat suppliers seriously.** With ISA2027, how you manage your own supply chain matters more.
- **Plan ahead.** Audit providers book up, and gap closing takes months, not weeks.

## Final thoughts

TISAX can look like a heavy compliance exercise, but done well it simply raises the security maturity of the whole company, and it opens doors in the automotive market. In upcoming posts I'll go deeper into the ISA controls, scoping, and how to prepare for the assessment step by step.


---

**Sources:** [ENX: VDA ISA2027 released](https://enx.com/news/ISA2027) and [BSI: TISAX ISA2027, what you need to know](https://www.bsigroup.com/en-GB/insights-and-media/insights/blogs/tisax-isa2027-what-you-need-to-know/).
