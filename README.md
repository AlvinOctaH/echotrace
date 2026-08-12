# EchoTrace

Group Project Documentation & Assessment Platform for Robotics & AI Engineering students.

## Problem
- No structured documentation from group projects
- Unclear individual roles/contributions within a team
- Students graduate without concrete proof of their project work
- Lecturers struggle to assess individual contribution fairly

## Solution
A non-AI, algorithm-based Contribution Attribution Engine that scores individual contribution using:
- AST parsing for code complexity
- File criticality weighting
- Temporal commit pattern analysis
- PR review activity
- Graph-based collaboration analysis

## Status
🚧 Early development — Phase 1 (Foundation setup)

## Tech Stack
- Backend: FastAPI (Python)
- Frontend: React
- Database: PostgreSQL (Neon/Supabase)
- Storage: Cloudflare R2
- CI/CD: GitHub Actions
