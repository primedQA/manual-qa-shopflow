# ShopFlow E-Commerce — QA Portfolio Project

> **Manual QA Showcase** · Test Plan · Test Strategy · 56 Test Cases  
> Part of a QA consultancy portfolio demonstrating real-world quality engineering practices.

---

## Overview

This project demonstrates a complete manual QA engagement for **ShopFlow**, a fictional e-commerce platform undergoing a major release (v2.4). The release introduces:

- A redesigned multi-step checkout flow
- New **guest checkout** feature (no account required)
- **PayPal integration** alongside existing Stripe payments

The deliverables in this repository reflect the documentation a senior QA consultant would produce on a real client engagement — from the initial test strategy through to structured, executable test cases.

---

## Deliverables

| Document | Description | Pages |
|---|---|---|
| [`ShopFlow_Test_Plan_v1.0.docx`](./ShopFlow_Test_Plan_v1.0.docx) | Master test plan: scope, objectives, schedule, risk register, roles, defect management | ~14 pages |
| [`ShopFlow_Test_Strategy_v1.0.docx`](./ShopFlow_Test_Strategy_v1.0.docx) | QA strategy: testing philosophy, methodology, tooling decisions, metrics framework | ~12 pages |
| [`ShopFlow_Test_Cases_v1.0.docx`](./ShopFlow_Test_Cases_v1.0.docx) | 56 structured test cases across 9 feature areas (landscape format) | ~18 pages |

---

## Test Case Coverage

| # | Feature Area | Test Cases | Notes |
|---|---|---|---|
| 1 | Authentication | 10 | Registration, login, lockout, password reset, session |
| 2 | Product Catalog | 6 | Search, filter, sort, PDP, out-of-stock |
| 3 | Shopping Cart | 9 | Add/remove/update, persistence, promo codes |
| 4 | Checkout Flow | 6 | Address validation, shipping, tax, order summary |
| 5 | Guest Checkout | 6 | **New in v2.4** — Full guest flow, isolation from accounts |
| 6 | Payment — Stripe | 6 | Regression suite: success, decline, 3DS, expired card |
| 7 | Payment — PayPal | 6 | **New in v2.4** — Full PayPal sandbox flow |
| 8 | Order Management | 5 | Order history, cancellation, email confirmation |
| 9 | Negative / Security | 6 | SQL injection, XSS, price manipulation, auth bypass |
| | **Total** | **56** | |

---

## What This Project Demonstrates

**Test Planning**
- Writing a comprehensive test plan that stakeholders can actually read and act on
- Risk register with likelihood/impact matrix and mitigations
- Clear entry and exit criteria — not vague checklists
- Realistic schedule and resource planning

**Test Strategy**
- Shift-left quality philosophy articulated clearly
- Risk-based prioritization framework with scoring rationale
- Testing quadrants mapping (Agile Testing Quadrants)
- Tool selection decisions with justification
- Test data strategy including PII handling

**Test Case Design**
- Structured format: preconditions, numbered steps, expected results
- Proper use of test design techniques (equivalence partitioning, boundary value analysis, state transition)
- Coverage of happy path, negative, edge case, and security scenarios
- Priority classification tied to business risk
- Realistic use of Stripe and PayPal test accounts (documented references to official sandbox docs)

---

## Test Design Techniques Applied

| Technique | Where Applied |
|---|---|
| Equivalence Partitioning | Auth (valid/invalid credentials), payment methods |
| Boundary Value Analysis | Cart quantity limits, address field lengths |
| Decision Table Testing | Promo code logic, shipping cost calculation |
| State Transition Testing | Cart lifecycle, order status workflow |
| Error Guessing | Payment failures, session edge cases |
| Security Testing (basic) | XSS, SQL injection, IDOR, client-side price manipulation |

---

## Tools Referenced in This Project

| Category | Tool |
|---|---|
| Test Management | Jira + Zephyr Scale |
| UI Automation | Playwright (JavaScript) — see [automation portfolio repo](#) |
| API Testing | Postman + Newman — see [API testing portfolio repo](#) |
| CI/CD | GitHub Actions |
| Defect Tracking | Jira |
| Cross-Browser | BrowserStack |
| Database Validation | DBeaver + SQL |

---

## Related Portfolio Projects

> This is **Project 1 of 4** in a QA consultancy portfolio.

| Project | Skills | Repo |
|---|---|---|
| **ShopFlow Manual QA** ← you are here | Test Plan, Strategy, Test Cases | This repo |
| ShopFlow Playwright Automation | Playwright JS, POM, GitHub Actions CI | [Link](#) |
| Database Testing Suite | SQL validation, schema testing, data integrity | [Link](#) |
| Postman API Testing Collection | REST API testing, Newman CLI, contract testing | [Link](#) |

---

## About

This project is part of a QA consultancy portfolio built to demonstrate real-world senior QA engineering skills across manual testing, automation, API testing, and database validation.

All company names, products, and data in this repository are fictional and created for portfolio purposes only.

---

*Senior QA Consultant · 8 Years Experience · Available for Engagements*
