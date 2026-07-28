# CareerOS — Product Brainstorm

## Initial Idea

I want to build an app specifically for Computer Science students going through internship and new grad recruiting.

The first thought was to build an "operating system for your CS career," but that is intentionally too ambitious for an MVP.

Instead, the MVP should focus on one painful problem:

> Help CS students stay organized throughout recruiting.

---

## The Problem

Today, students manage recruiting using many disconnected tools.

Typical workflow:

- Google Sheets for applications
- Google Calendar for interviews
- LeetCode profile for problem counts
- Notes app for interview notes
- Notion for miscellaneous tracking

Nothing gives them one place to understand:

- Where they've applied
- What's coming up
- How recruiting is going overall

---

## Product Vision

The operating system for every CS student's recruiting journey—from first LeetCode problem to first job offer.

The MVP is **not** the operating system.

The MVP is simply the recruiting tracker.

---

## Core Features

The application only has three pillars.

### 1. Applications

Track every application.

Fields:

- Company
- Role
- Location
- Date Applied
- Current Status
- Referral
- Notes

Statuses:

- Wishlist
- Applied
- OA
- Recruiter
- Technical
- Final
- Offer
- Rejected

Users should be able to view applications as:

- Table
- Kanban board

---

### 2. Interviews

Every interview belongs to an application.

Track:

- Date
- Time
- Interview type
- Notes
- Questions asked

Examples:

Technical

Behavioral

Recruiter Screen

System Design

Final Round

Users should have:

- Calendar view
- Upcoming interview widget
- Timeline on each application page

---

### 3. LeetCode

Users manually track:

Easy

Medium

Hard

Display:

Total solved

Daily streak

Goal progress

Topic breakdown can be added later.

Do NOT integrate with LeetCode for MVP.

---

## Dashboard

Dashboard should answer one question:

"How is my recruiting going?"

Show:

Applications

Upcoming interviews

LeetCode progress

Goals

Recent activity

This should become the page users open every morning.

---

## Design Philosophy

The app should feel:

- Minimal
- Fast
- Motivating

Avoid looking like enterprise software.

Think:

GitHub

Linear

Notion

Instead of Salesforce.

---

## Non Goals

Do NOT build:

- AI interviewer
- Resume builder
- Networking platform
- Offer comparison
- Salary negotiation
- Browser extension
- Mobile app

Those belong after MVP.

---

## Future Vision

Eventually this product grows into CareerOS.

Possible future modules:

- Resume
- Networking
- Referrals
- AI Interview Coach
- AI Recruiting Coach
- Recruiting Wrapped
- Internship journal
- Career timeline
- Public recruiting profile

But none of these should influence MVP architecture unnecessarily.

---

## Success Criteria

A successful MVP means:

A student can manage an entire recruiting season without needing Google Sheets.

The application becomes something they open every day during recruiting.

---

## Guiding Principle

Every feature should answer this question:

"Does this make recruiting easier for a CS student?"

If the answer is no, it should not be built.

---

## Development Order

1. Authentication
2. Database
3. Applications
4. Interviews
5. LeetCode
6. Dashboard
7. Polish

Never work on stretch features before MVP is complete.

---

## Engineering Principles

- Keep components reusable.
- Keep backend APIs RESTful.
- Favor simplicity over cleverness.
- Build for maintainability.
- Avoid premature optimization.
- Write clean TypeScript and Python.
- Use strong typing everywhere.
- Add tests for business logic.

---

## Definition of MVP

The product is complete when a user can:

- Sign in
- Create applications
- Update recruiting stages
- Schedule interviews
- Record interview notes
- Track LeetCode progress
- View recruiting dashboard

Nothing else is required before launch.

---

## Long-Term Vision

This is **not** another productivity app.

This is the beginning of an operating system for the recruiting journey of every CS student.
