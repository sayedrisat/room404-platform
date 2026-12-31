# ROOM_404 Platform Website
## Software Requirements Specification (SRS)

**Version:** 1.0  
**Status:** Draft for approval  
**Project start:** 1 January 2027

---

## 1. Overview

ROOM_404 will build its own platform website. The website will serve two main purposes:

1. **Project Gallery:** Showcase the projects built by the ROOM_404 team, including project previews, features, and the developer who worked on each feature.
2. **Services Platform:** Present the services offered by ROOM_404 so clients can request work from the platform.

Clients will not hire an individual developer directly. A client will submit a project request to the platform only.

---

## 2. Project Goals

- Give every team member real project experience in a professional working environment.
- Create visible proof of work for each developer through feature credits.
- Present ROOM_404 projects and services in one clear, trusted place.
- Help clients understand what ROOM_404 can build and how to start a project.
- Follow a real development workflow using GitHub issues, branches, pull requests, reviews, and testing.

---

## 3. Target Users

### 3.1 Visitor
A visitor can explore the landing page, services, project gallery, project details, and team profiles. A visitor can also submit a project request through the contact form.

### 3.2 Client
A client can review the services and past projects, then submit project details, budget range, and deadline through the contact form. The client works with the platform, not with one developer directly.

### 3.3 Developer
A developer can view their public profile, skills, stack, GitHub link, and the features they contributed to. In Version 1, developers do not need to log in.

### 3.4 SQA and Reviewer
Susmita will handle testing and review support at the start of the project. As the number of pull requests grows, other team members can also join review work.

### 3.5 Admin / Maintainer
Muhammad is the project admin and maintainer. He manages platform content, reviews client requests, and gives final merge approval.

---

## 4. Roles and Responsibilities

The project will follow a clear role system, similar to a real open source project workflow.

| Role | Responsibility |
|---|---|
| Admin / Maintainer | Final decisions, task assignment, and merge approval |
| Frontend Developer | Landing page, project gallery, project details, developer popup, and responsive UI |
| Backend Developer | APIs for projects, developers, feature credits, and contact requests |
| Fullstack Developer | Admin forms, gallery detail integration, and end to end features |
| SQA / Reviewer | Test cases, bug reports, pull request review support, and quality checks |
| Contributor | Claims one available GitHub issue at a time through the claim system and submits a pull request for review |

Admin and Mentor roles will be assigned manually only. They will not be self selectable.

---

## 5. Version 1 Scope

Version 1 will include the following features:

### 5.1 Landing Page
- Clear headline and subheadline
- Short explanation of what ROOM_404 does
- Project preview section
- Services preview
- Clear call to action to start a project
- A visitor should understand the platform within 5 seconds

### 5.2 Services Section
The platform will present services such as:
- Web development
- Frontend development
- Backend API development
- Bug fixing
- Website maintenance
- SQA testing

### 5.3 Project Gallery
- Project cards with preview image
- Project title and short description
- Tech stack
- Category filter
- Link to project details

### 5.4 Project Detail Page
- Project problem
- Project solution
- Feature list
- Tech stack
- Live preview link, if available
- Feature credits for each developer

### 5.5 Feature Credit and Developer Popup
- Each feature will show a small circular profile of the developer who worked on it
- Clicking the profile will open a popup
- The popup will show the developer name, stack, role, GitHub link, and contributed features

### 5.6 Team Section
- Developer profile
- Stack and role
- GitHub link
- Projects and features they worked on

### 5.7 Contact / Project Request Form
The form will collect:
- Client name
- Client email
- Service type
- Budget range
- Expected deadline
- Project details

### 5.8 Admin Panel
Muhammad will be able to:
- Add and edit projects
- Add and edit developer profiles
- Add and edit feature credits
- View contact form submissions

---

## 6. Out of Scope for Version 1

The following features will not be included in Version 1:

- Client dashboard
- Online payment
- Direct chat between client and developer
- Developer hiring or shortlist system
- Developer ranking system

These features may be considered for Version 2. The first priority is to launch the landing page, project gallery, feature credits, services, and contact form.

---

## 7. Development Workflow and Claim System

The team will follow a real job environment workflow with the full open-agent style claim system, approved by Muhammad on 31 December 2026. The complete saved rule set is in `ROOM404_GITHUB_CLAIM_SYSTEM.md` beside this SRS, and it will go into the repository `CONTRIBUTING.md`, templates, labels, and claim bot or GitHub Actions workflow when the repository is created.

1. Work will be divided through GitHub issues with acceptance criteria, stack labels, and level labels.
2. Only an open issue with `status: available` can be claimed. Issues may be released in waves announced on Discord.
3. A contributor reads the acceptance criteria, comments `/claim`, and waits for the bot to confirm assignment before coding.
4. One person may hold only one active claimed issue at a time.
5. Levels: `good first issue` only for contributors with no merged pull request in this repository, `level: medium` needs 1 merged pull request, and `level: hard` needs 2 merged pull requests.
6. The bot checks that the issue is open, unclaimed, and available, that the claimant has no other active claim, is not in cooldown for that issue, and meets the level requirement.
7. A pull request must be opened within 48 hours of claiming. The bot reminds at 36 hours and releases expired claims back to `status: available`.
8. `/unclaim` releases a contributor own issue. `/assign @login` is maintainer only, and a maintainer can release any claim.
9. Each task uses a separate branch such as `issue-12-project-gallery-card`, from a fork with the ROOM_404 repository as `upstream`.
10. One issue per pull request, with `Closes #<issue-number>` in the description. Typecheck, lint, and tests must pass, and tests must not call a real API, LLM, or database.
11. When a linked pull request is in review, the claim timer pauses. If changes are requested, the contributor responds or pushes fixes within 48 hours.
12. Peer review is part of the workflow, with a target of at least two peer reviews per contributor each week once active. A peer approval on the latest commit adds `peer-approved` and puts the pull request in the maintainer queue.
13. Every pull request must be reviewed and CI must pass before merging. No code will be merged into the main branch without review. Final merge approval stays with the maintainer.
14. SQA will test the feature and report bugs clearly. Susmita handles test and review support at the start.
15. Feature credits will be added to the project detail page after the work is accepted.

---

## 8. Initial Task Division

This is a proposal and will be finalized after approval:

- **Frontend team:** Landing page, gallery cards, project detail UI, developer popup
- **Backend team:** Project API, developer API, feature credit API, contact form API
- **Fullstack team:** Gallery detail integration and admin forms
- **SQA:** Test cases, bug reports, and pull request review support
- **Admin / Maintainer:** Final decisions and merge approval

The final tech stack and stack based task split are still pending approval.

---

## 9. Non Functional Requirements

- The website must work well on mobile, tablet, and desktop.
- Pages should load quickly and feel smooth.
- The design should be clean, modern, and easy to understand.
- Text should be clear and professional.
- Forms should validate required fields before submission.
- Admin access must be protected.
- The codebase should be organized so new contributors can understand it easily.

---

## 10. Acceptance Criteria

Version 1 will be considered done when:

- The landing page is live and opens from a public link.
- At least 3 projects are visible in the project gallery.
- At least 1 project detail page shows working feature credits.
- Clicking a developer profile opens the developer popup correctly.
- The contact form can be submitted successfully.
- The admin can view contact form submissions.
- The layout works correctly on mobile and desktop.
- SQA testing is completed and critical bugs are fixed.

---

## 11. Pending Decisions

The following decisions are still pending:

1. Approval of this SRS
2. Final tech stack
3. GitHub repository visibility: public or private
4. Final project name, if different from ROOM_404 Platform
5. Final task split by stack
6. Announcement timing and exact announcement text

No repository, issue, or announcement should be created until Muhammad approves these decisions.
