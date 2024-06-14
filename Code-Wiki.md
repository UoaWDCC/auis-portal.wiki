# Documentation for all code
_This page contains an explanation for, and information about, all the code within the repo_

## High-Level Design Decisions
- We are using Postgres as it allows us to use pessimistic locking for ticket bookings (to make sure we don't end up selling two tickets when only one is available)
- Express and Node for backed
- TailwindCSS and DaisyUI for frontend design
- Clerk for authentication
- Typescript for type security

## Code Explained
Our project is split into four folders
- Database: Docker image for running the Postgres database
- API: Backend
- Web: Frontend
- Strapi: Content Management System (CMS)

## Database
- README.md: instructions for running database
- fly.toml: Used for hosting on our WDCC Fly server
- docker-compose.yml: File that is used to create a docker container

## 
