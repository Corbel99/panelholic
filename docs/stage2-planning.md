# Panelholic — Project Planning (Stage 2)

🇬🇧 **English** | 🇫🇷 [Français](stage2-planning.fr.md)

> Holberton School Portfolio Project — Author: Thomas Corbel

---

## Project Overview

**Panelholic** is a responsive web application for comic and BD collectors. It displays the collection as a virtual bookshelf: each series is a row of book spines, and missing volumes appear as transparent.

This is a solo project, with a final deadline in March 2027: the French professional certification "Web and Web Mobile Developer" (RNCP level 5).

Details on the idea, scope and risks are available in the [Stage 1 Report](stage1-report.md).

---

## High-Level Plan

### Timeline

| Stage | Period | Milestones / deliverables |
|---|---|---|
| **Stage 1** — Idea Development | Nov 30 – Dec 11, 2026 | ✅ Stage 1 Report approved, app name chosen (Panelholic) |
| **Stage 2** — Project Planning | December 2026 | Project plan (this document) |
| **Stage 3** — Technical Documentation | Dec 14, 2026 – Jan 15, 2027 | Technical documentation: mockups, database, architecture |
| ↳ *Early development* | *Alongside Stage 3* | 🏁 **End of December**: user account · 🏁 **Mid-January**: collection management |
| **Stage 4** — MVP Development | Jan 18 – Feb 26, 2027 | 🏁 **End of January**: library view · 🏁 **Mid-February**: series page · End of February: testing and fixes |
| **Stage 5** — Project Closure | Mar 1 – 18, 2027 | Presentation video, RNCP project report, certification exam |

### Gantt Chart

```mermaid
gantt
    title Panelholic — Project Plan
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Stage 1
    Idea Development               :done, s1, 2026-11-30, 2026-12-11

    section Stage 2
    Project Planning               :active, s2, 2026-12-14, 3d

    section Stage 3
    Technical Documentation        :s3, 2026-12-14, 2027-01-15
    Early development              :dev, 2026-12-16, 2027-01-15
    User account                   :milestone, m1, 2026-12-31, 0d
    Collection management          :milestone, m2, 2027-01-15, 0d

    section Stage 4
    MVP Development                :s4, 2027-01-18, 2027-02-26
    Library view                   :milestone, m3, 2027-01-31, 0d
    Series page                    :milestone, m4, 2027-02-15, 0d

    section Stage 5
    Project Closure                :s5, 2027-03-01, 2027-03-18
```

### Why Start Development During Stage 3

The RNCP certification in March requires a finished project and a 30 to 50-page project report. Starting development at the end of December, alongside the technical documentation, leaves time for testing, fixes and writing the report.

The first two features (user account and collection management) also require the fewest interface decisions, so they can move forward while the mockups and documentation are being finalized.

### Progress Tracking

- **Day to day**: GitHub Projects Kanban board linked to the repository (To do / In progress / Done).
- **Regular check-ins**: weekly with peers, every two weeks with the staff, and at the end of each stage (see the detailed communication plan in the [Stage 1 Report](stage1-report.md)).
- **User testing**: friends and family test the app after each completed feature.
