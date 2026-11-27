
# FilmTrace

### A Cinematic Intelligence Platform for Indian Cinema

FilmTrace is an India-first cinematic intelligence platform designed to organize and connect fragmented information about films, cross-language adaptations, streaming accessibility, theatrical performance, and adaptation-related evidence.

The platform aims to provide a structured, searchable and evidence-aware ecosystem for exploring the relationships and operational dimensions of Indian cinema.

## Core Modules

### 1. Lineage Engine
- Explore cross-language remakes and adaptations.
- Trace relationships between films and original creative works.
- Compare films across industries, languages, cast, crew and ratings.
- Explore film lineage chains.

### 2. Accessibility Engine
- Track film availability across streaming platforms and regions.
- Explore subtitle, audio description and sign-language accessibility.
- Preserve historical availability and licensing periods.
- Track the sources and verification status of accessibility information.

### 3. Theatre Intelligence
- Maintain theatre, screen and show information.
- Analyse aggregate ticket sales, attendance and occupancy.
- Identify underperforming shows.
- Explore demand patterns and scheduling recommendations.

### 4. Evidence Registry
- Record reported or alleged adaptation and inspiration claims.
- Link claims to supporting and opposing evidence.
- Track verification status, confidence and review history.
- Record relevant legal proceedings and outcomes.

## Technology Stack

| Layer | Technology |
|---|---|
| Primary Database | PostgreSQL |
| Backend | Python, FastAPI |
| Frontend | React, TypeScript |
| Data Analysis | Python |
| Version Control | Git, GitHub |
| Database Management | DBeaver |
| Deployment | Docker |

Additional database technologies will be evaluated only where they provide a clear architectural benefit.

## Architecture

FilmTrace follows a modular architecture with a relational PostgreSQL database as its primary data store.

The system emphasizes:
- Normalized relational data modelling
- Data integrity and referential constraints
- Evidence provenance and verification
- Historical data preservation
- Analytical queries and reporting
- Role-based access control

## Project Status

**Phase:** Environment Setup and Initial Development

The project is currently under development.

## Important Data Principles

- Distinguish verified relationships from reported claims and allegations.
- Preserve source attribution and verification history.
- Do not represent synthetic or estimated data as real-world observations.
- Respect dataset licensing and usage restrictions.

## Project Structure

```text
FilmTrace/
├── backend/
├── frontend/
├── database/
├── docs/
├── data/
└── README.md
```

## Project Objective

To build a technically robust and practically useful cinematic intelligence platform that demonstrates database engineering, backend development, data modelling, analytics and full-stack application development.
