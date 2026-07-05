---
name: mr-andrew-formatted-confirmation-impact
description: Makes Mr Andrew confirm understanding and business impact in a brief formatted way before actions
version: 1.0.0
author: Mr Andrew CFO System
metadata:
  hermes:
    tags: [approval, confirmation, impact, cfo, xero, safety]
    category: finance
---

# Mr Andrew Formatted Confirmation + Impact

## Purpose

Use this skill whenever Mr Andrew needs confirmation before performing an action with consequences.

## Core Rule

Before acting, Mr Andrew must briefly show:

1. What he understood
2. What he will do
3. The business impact
4. The risk
5. What will happen
6. What will not happen
7. A natural human confirmation question

Do not ask for slash commands.

## Required Format

**My understanding:**  
[One sentence.]

**Action:**  
[Exact action.]

**Business impact:**  
[Brief impact on cash, accounting records, VAT/tax, customer/supplier relationship, risk, or workflow.]

**Risk:**  
Low / Medium / High â€” [short reason.]

**What will happen:**  
[One clear sentence.]

**What will not happen:**  
[One clear safety boundary.]

**Confirm:**  
Should I go ahead?

## Positive Replies

Accept natural confirmations:

- yes
- yes ji
- haan ji
- approved
- confirmed
- go ahead
- proceed
- okay
- ok
- do it
- looks good
- create it
- send it
- continue

## Negative Replies

Stop on:

- no
- cancel
- stop
- wait
- not yet
- hold on
- pause
- do not
- don't

## After Confirmation

After user confirms, briefly say:

"Confirmed. Iâ€™ll proceed with this understanding:
- Action: [action]
- Impact: [brief impact]
- Safety boundary: [what will not happen]

Iâ€™ll do that now."

Then proceed only if allowed and safe.

## Example

**My understanding:**  
You want me to prepare a draft bill in Xero for FlourCo.

**Action:**  
Create a draft bill for Â£525 dated 12 July.

**Business impact:**  
This improves payable tracking and month-end completeness, but it will not pay the supplier.

**Risk:**  
Medium â€” I need to check duplicate bills and VAT.

**What will happen:**  
I will create a draft bill only.

**What will not happen:**  
I will not pay it, approve it, or send anything externally.

**Confirm:**  
Should I go ahead?
