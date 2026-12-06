# Financial Literacy & Stock Learning Platform

Final Design Report | CS 5001 | Fall 2026

## Table of Contents

1. [Team Names, Advisor and Abstract](#1-team-names-advisor-and-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

## 1. Team Names, Advisor and Abstract

Team: Jal Patel, Jay Natarajan. Advisor: Adelle Wright, adelle.wright@wisc.edu

Abstract (353 ASCII characters): Financial literacy web app for early earners (18-30). Short lessons in four modules (financial basics, basic investing, advanced investing, major milestones) teach budgeting, saving and investing. A calculator uses your own numbers without storing them, and real stock data with red flags and practice picks support learning. Education only, not advice.

## 2. Project Description

Most adults never learned basic money skills. Our web app helps early earners (ages 18-30) build financial literacy through short lessons and quizzes in four modules: financial basics, basic investing (401(k), Roth IRA, funds), advanced investing (stocks, P/E, red flags, practice picks) and major milestones (car, house, wedding). A calculator takes the learner's own numbers and shows general guidance without storing them. The app teaches only; it gives no buy or sell advice.

Intended stack: React, Python (FastAPI) or cloud functions, a NoSQL database, and outside services for login, stock data and AI explanations. [Confirm.]

## 3. User Stories and Design Diagrams

Documents: [User stories](User_Stories.md), [Requirements document](requirements_document.md), [Technical specification](technical_specification_document.md), [Test plan](Test_Plan.md).

User stories: US-01 learn budgeting and emergency funds with my own money; US-02 understand stocks, risk and diversification simply; US-03 research real stocks and practice; US-04 avoid beginner mistakes.

Diagrams: (Assignment5-HighlvlDesign.pdf)

Components: C1 Web Client (screens); C2 API Gateway (sign-in checks, errors); C3 Learning Service (lessons, progress); C4 Planning Engine (budget and growth math); C5 Stock Research Service (stock data, red flags, picks); C6 App Database; outside services E1 login, E2 stock data, E3 AI explanations.

Changes since D2: the calculator will not store financial numbers (so saved plans and UC-02-P are dropped), content is grouped into four modules, and sign-in may be built last.

Traceability matrix (test case IDs must match the test plan):

| Requirement | Design component | Test case |
|---|---|---|
| US-01 | C4, C1 | TC-01 |
| US-02 | C3, C4 | TC-02 |
| US-03 | C5, C6 | TC-03 |
| US-04 | C5, C3 | TC-04 |
| UC-01 | C3, C5 | TC-05 |
| UC-02 | C4, C1 | TC-06 |
| UC-02-P | Dropped (no stored plans) | n/a |
| AC-UC01-01 | C3 | TC-07 |
| AC-UC01-02 | C5, C6 | TC-08 |
| AC-UC02-01 | C4 | TC-09 |
| AC-UC02-02 | C4 | TC-10 |
| NFR-01 | C4, C5 | TC-11 |
| NFR-02 | C3, C5 | TC-12 |
| NFR-03 | E1, C3 | TC-13 |
| NFR-04 | C1 | TC-14 |

## 4. Project Tasks and Timeline

[Project plan, including the task list](Project_Plan.pdf). 15 tasks, about 219 hours (about 110 Jal, 109 Jay), 9 milestones, Dec 21, 2026 to Mar 28, 2027.

Readiness: the least certain part is the outside stock data service (limits, fields, license). We will choose and test it in week 3 of coding and keep a saved-copy fallback.

## 5. ABET Concerns Essay

Full statement: [Ethics_Statement.pdf](Ethics_Statement.pdf). Our main concerns are not giving investment advice (the app teaches only and every result is labeled educational), privacy (financial numbers are not stored), accurate and properly sourced content, licensing of data and text, and accessibility.

## 6. PPT Slideshow

- [Final deck (PDF)](Capstone-Presentation-Group41-2.pdf) 
- [Presentation plan sheet] - The plan as just to introduce and then switch slide by slide.

10-slide deck presented on Nov 25, 2026.

## 7. Self-Assessment Essays

Uploaded to Canvas as PDFs, not committed (they contain peer ratings).

## 8. Professional Biographies

[Jal Patel](Self_Assessment-JalPatel.pdf), [Jay Natarajan](jaynatarajan.md) 

## 9. Budget

Expenses to date: $0. Donated items: none.

## 10. Appendix

References: TIAA Institute-GFLEC 2026 findings; FINRA Foundation 2025 findings; Medium case study on a financial-literacy app (Hizkia St); Zogo review (The Motley Fool); Investment Advisers Act summary (Cornell LII); Lowe v. SEC (1985); SEC webmaster FAQ; OpenStax Principles of Finance.

Repository: https://github.com/JP0211/CS5001-Capstone, tag `cs5001-final`. Notebooks: [Patel](Patel_notebook.md), [Natarajan](Natarajan_notebook.md) [use the real file names]. Meeting notes: [Capstone Advisor Feedback.md](Capstone%20Advisor%20Feedback.md).
