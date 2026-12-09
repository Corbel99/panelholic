# Panelholic — Stage 1 Report

*For comic and BD addicts*

🇬🇧 **English** | 🇫🇷 [Français](stage1-report.fr.md)

> Holberton School Portfolio Project — Stage 1: Team Formation, Brainstorming and MVP
> Author: Thomas Corbel

---

## Table of contents

1. [Team Formation](#1-team-formation)
2. [Brainstorming](#2-brainstorming)
3. [Decision and Refinement](#3-decision-and-refinement)
4. [MVP Summary](#4-mvp-summary)

---

## 1. Team Formation

### Introduction

This is a **solo** project.

**Background**: career change after working in the restaurant and retail industries. Full-stack developer training at Holberton School (Rennes, France) since June 2026, starting from zero. Languages practiced: C, Python, SQL, and JavaScript (currently learning).

**Strengths**:
- **Creativity**: as an artist, I bring my visual universe into my projects.
- **Rigor**: I need a clear framework and I stick to it (Betty and PEP 8 coding standards, strict procedures in my previous jobs).
- **Eagerness to learn**: four languages tackled in six months, with personal projects on the side.

**Interests**: drawing, fantasy worlds, video games, reading.

### Project Manager

**Thomas Corbel.** As this is a solo project, I handle the coordination and follow-up of every stage.

### Working Norms

- **Organization**: task tracking with **GitHub Projects** (Kanban board: To do / In progress / Done), linked to the project repository.
- **Schedule**: during training hours once the weekly projects are done, plus short evening sessions. Weekends are kept for rest, to stay sustainable over time.
- **Decisions and blockers**: I make decisions alone, following a step-by-step approach:
  1. official documentation (including in English);
  2. an AI assistant, to understand a concept or fix an error;
  3. fellow students (peer learning);
  4. Holberton staff, for persistent blockers or major decisions.

### Communication During Development

| With whom | How | Frequency | Purpose |
|---|---|---|---|
| **Peers** | Discord (voice call with screen sharing) | **Once a week** | Share progress, get part of the code reviewed, gather feedback on the interface |
| **Peers** | Discord (messages) | **As needed** | Get unblocked after searching on my own (documentation, then AI) |
| **Holberton staff** | Google Meet or Discord (call) | **Every 2 weeks**, and at the end of each stage | Validate progress against the SMART objectives, flag risks |
| **Holberton staff** | Discord (messages) | **As needed** | Persistent blockers or major technical decisions |
| **Friends and family** (family, friends, acquaintances) | In person, by having them test the app | **After each completed feature** | Test the app as real users, gather feedback on ease of use and the interface |

Progress is visible at all times on the repository's GitHub Projects board, so peers and staff can follow the project between check-ins.

### Technical Roles

I take on all three roles, with an equivalent level in each, which matches the full-stack profile I am aiming for. I work through them in this order:

1. **UI Designer**: I first design the screens in Figma (desktop and mobile). The mockups define what the app must display, and therefore the data it needs.
2. **Back-end Developer**: I then design the database and the server (API). The front-end needs this data to work.
3. **Front-end Developer**: finally, I build the pages and connect them to the API to make them dynamic.

### Stakeholders

| Stakeholder | Role | Impact on the project |
|---|---|---|
| Thomas Corbel | Project manager and developer | Total: designs, develops and delivers |
| Holberton staff | Supervises and validates each stage | High: sets the framework and deadlines, validates the deliverables |
| RNCP jury (DWWM title) | Assesses the project for the French professional certification | High: the project must cover the required skills |
| Comic and BD collectors | Target users of the application | High: their needs define the features |

---

## 2. Brainstorming

### Method

- **Mind mapping** based on my interests (drawing, fantasy, video games, reading, metal music).
- **Real-world problems**: starting from difficulties experienced by me or people around me.
- **SCAMPER**: idea 4 comes from **combining** the principle of idea 1 (a collection with missing slots) with metal music.
- Each idea is reframed as a **"How Might We…?"** question.

### Mind Map

```mermaid
mindmap
  root((Brainstorming))
    Passions
      Drawing and reading
        Comics, BD, manga
          Idea 1 - Collection manager
      Fantasy and role-playing games
        Game master
          Idea 2 - Game master platform
      Metal music
        Love of classification
          SCAMPER - Combine with idea 1
            Idea 4 - Metal Panini album
    Real-world problems
      People around me
        Accessibility of places
          Idea 3 - Accessible places directory
```

### Ideas Explored

**Idea 1 — Comic / BD / manga collection manager**
- *Problem*: a collector following many series no longer knows, standing in front of a shelf, which volumes they own and which ones are missing.
- *How might we* help collectors see at a glance where they stand in each of their series?
- *Imagined features*: list series and owned volumes, show missing volumes as transparent, volume details (author, illustrator, release dates), average price of missing volumes, where to find them.

**Idea 2 — Game master platform (tabletop role-playing games)**
- *Problem*: game masters juggle notes, maps, player inventories and their scenario, and must improvise when players go off script.
- *How might we* help game masters prepare, run and share their game from a single tool?
- *Imagined features*: share maps and inventories with players, a scenario-building interface, an AI assistant for improvisation. A generic tool, adaptable to any game, with no copyrighted content.

**Idea 3 — Directory of accessible places**
- *Problem*: people with disabilities cannot know, before going somewhere, whether a place is accessible to them.
- *How might we* help people with disabilities know in advance whether a place suits their needs?
- *Data*: available through the French public API Acceslibre.
- *Open question*: this public service already covers the need. The added value remains to be defined and would require interviewing the people concerned.

**Idea 4 — The metal "Panini sticker album"**
- *Problem*: metal subgenres are numerous and interconnected, which makes them hard to navigate.
- *How might we* make the history and connections between metal subgenres fun to discover?
- *Concept*: each subgenre is a collectible sticker (history, influences, connections), unlocked when the user listens to bands from that subgenre.
- *Open question*: how to know what the user has listened to (connection to a streaming service, or manual input).

### Evaluation Criteria

Each idea is scored from 1 to 5 per criterion. Higher is better (for risks, 5 = low risk).

| Criterion | Question |
|---|---|
| Feasibility | Can I build it alone before March 2027? |
| RNCP coverage | Does it require a front-end, a server, an SQL database and some NoSQL? |
| Impact | Does it solve a real problem for real users? |
| Motivation | Do I want to spend months on it? |
| Risks | Does it depend on things I don't control? |

### Ranking

| Rank | Idea | Feasibility | RNCP | Impact | Motivation | Risks | **Total** |
|---|---|---|---|---|---|---|---|
| 1 | Comic / BD / manga collections | 5 | 4 | 4 | 5 | 3 | **21/25** |
| 2 | Metal Panini album | 4 | 4 | 3 | 4 | 3 | **18/25** |
| 3 | Game master platform | 2 | 5 | 2 | 4 | 2 | **15/25** |
| 4 | Accessible places directory | 3 | 4 | 3 | 2 | 2 | **14/25** |

### Reasons for Rejection

- **Metal Panini album**: closer to a game than a tool, with a large amount of content to write (the history of dozens of subgenres) and a dependency on a streaming service.
- **Game master platform**: too ambitious for a solo project within the timeframe (real-time features, maps, AI). In a market served by established, feature-rich tools, standing out would require even more advanced features.
- **Accessible places directory**: duplicates a free public service (Acceslibre), with no added value identified at this stage. Finding one would require prior research with the people concerned, a field I don't know well enough yet.

The ideas not selected may be developed later as personal projects.

---

## 3. Decision and Refinement

### Problem

Collectors who follow many comic and BD series, often started but never completed, lose track of which volumes they own and which ones are missing. Standing in front of a shelf in a bookstore or comic shop, they risk buying a duplicate or missing the volume they need.

### Solution

A web application where collectors record their series and the volumes they own. The app offers two views:
- **The library**: all series arranged on virtual shelves. Each series appears as a row of book spines, with missing volumes shown as transparent. Collectors see the state of their whole collection at a glance.
- **The series page**: clicking a series opens the details of its volumes (covers, author, illustrator, release date), with missing volumes shown as transparent.

### Target Audience

Comic and BD readers and collectors who follow several series at once and struggle to keep a clear view of their collection. They are passionate adults who buy regularly in bookstores, specialized comic shops or second-hand.

**Typical user**: a collector with around twenty ongoing series, often incomplete, who wants to know what is missing before buying.

### Type of Application

A **responsive** web application, designed **mobile first** (built for the phone screen first, then adapted to desktop), to be used at home as well as standing in front of a shelf. Accessible from any browser, with no installation.

### Why This Idea

It received the highest score in the evaluation (21/25). It is the most balanced idea across all criteria:
- **Feasibility (5/5)**: the features can be built alone within the training period.
- **Motivation (5/5)**: it solves a problem I experience myself as a collector.
- **Impact (4/5)**: it solves a real problem for a clearly identified audience.
- **RNCP coverage (4/5)**: it involves front-end, back-end and a relational database.
- **Risks (3/5)**: the main risk, data availability, is mitigated by manual input.

### Competition and Positioning

Collection management apps already exist, some of them dedicated to comics and BD: **BDGest**, **Bubble**, **BDovore**, as well as general-purpose collection managers. They are mostly built around **catalogues and lists** (album search, detail pages, community, online purchase). I have used BDGest myself as a collector.

**What sets this project apart:**
- **A visual-first experience**: the collection is displayed like a real bookshelf, with book spines and missing volumes shown as transparent. The state of a series is clear at a glance, without reading a list.
- **Designed for in-store use**: a mobile-first design to quickly answer "do I already own this one?" in front of a shelf.
- **Simplicity**: the MVP focuses on the essentials (your collection and what's missing), with no community catalogue or sales.
- **An interface designed by an artist**, with a carefully crafted visual identity.

### Key Features and SMART Objectives

1. **User account**: by **the end of December 2026**, a user can sign up, log in and log out securely (hashed password, validation of all inputs). Each user can only access their own collection.
2. **Collection management**: by **mid-January 2027**, a logged-in user can add, edit and delete their series and volumes, with at least the title, volume number, author and illustrator.
3. **Library view**: by **the end of January 2027**, all of the user's series are displayed on shelves as book spines, with missing volumes shown as transparent, on both phone and desktop.
4. **Series page**: by **mid-February 2027**, clicking a series displays the details of its volumes. Covers and information are fetched automatically through APIs when available, and entered manually otherwise.

Late February – March 2027: testing, fixes, and writing the RNCP project report.

### Scope

**In scope (MVP)**:
- a responsive web application (phone and desktop);
- a secure user account (sign up, log in, log out);
- management of a **comic and BD** collection: adding, editing and deleting series and volumes;
- the library view (shelves and spines, missing volumes shown as transparent);
- the series page, with automatic retrieval of covers and information through APIs, and manual input as a fallback.

**Out of scope (future versions)**:
- manga;
- average price of missing volumes;
- where to find missing volumes (shops, online stores);
- a native mobile app (installed from an app store);
- social features (sharing a collection, connecting with other collectors).

### Risks and Mitigation

| Risk | Mitigation |
|---|---|
| **Incomplete data**: APIs have poor coverage of French and Belgian BD. | Manual input is always available. APIs are only a bonus. |
| **Dependency on external APIs**: rate limits, outages, terms of use (non-commercial use only for Comic Vine). | Store already-fetched results in a NoSQL database (cache) to avoid calling the API every time. Respect the terms of use. |
| **Limited time**: solo project, alongside other training projects and the search for a work-study position. | Tracking with GitHub Projects, SMART deadlines, strict scope. Any addition goes to future versions. |
| **Technologies to deepen**: Docker and authentication already used on the HBntory project (Flask back-office with PostgreSQL), JavaScript studied. A full solo project will require going further (JavaScript server if chosen, automated tests). | Build on the HBntory experience, and learn progressively following the approach defined in the working norms. |
| **Competition**: established apps already exist (BDGest, Bubble…). | Focus on the visual difference (bookshelf, spines, transparency) and in-store use, rather than on catalogue completeness. |
| **Security**: common vulnerabilities (SQL injection, XSS). | Parameterized queries, validation of all inputs, following OWASP and ANSSI recommendations. |

---

## 4. MVP Summary

**The problem**: comic and BD collectors who follow many series lose track of their collection. In front of a shelf, they no longer know which volumes they own, which leads to duplicates or missed volumes.

**The solution**: a responsive web application that displays the whole collection as a virtual library. Each series is a row of book spines, with missing volumes shown as transparent. A detailed page for each series completes the view, with information fetched automatically through APIs or entered manually.

**Why this choice**: it is the highest-rated idea from the brainstorming (21/25). Compared with existing apps, built around catalogues and lists, it stands out through a visual library experience. It is achievable alone within the training period, it comes from a problem I experience myself, and it covers the full skill set of a web developer: UI design, front-end, back-end, relational and NoSQL databases, and security.

**Potential impact**: a simple, visual tool that saves collectors time and prevents unnecessary purchases. The MVP lays a solid foundation for future features: manga support, price estimates, finding missing volumes, and social features.
