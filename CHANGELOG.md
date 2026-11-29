# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- [PS-4] Add auth, student, physio and api blueprints with their URL prefixes
- [PS-1] Add database models and relationships
- [PS-5] Add user registration, login, logout and session management
- [PS-23] Add lint, format and test scripts and a CI workflow for pull requests
- [PS-24] Add automated Claude PR review job to CI
- [PS-12] Add base layout, styling and appointment form frontend
- [PS-2] Add first database migration and database checks in CI
- [PS-3] Add physio_id to appointments, its migration and an inventory seed command
  - Add Avocoding conventions to CLAUDE.md
- [PS-6] Add physio and shared-resource availability checks for concurrent appointments
- [PS-7] Add student appointment booking, personal history and cancellation
- [PS-8] Add physio agenda, appointment management, clinical notes and shared inventory
- [PS-26] Add development-only seed command for dummy physio and client users
- [PS-9] Add a protected FullCalendar event feed with date filters and API documentation
- [PS-12] Complete shared base layout, role-based navigation and styling
- [PS-28] Validate client and physio roles when appointments are inserted or updated
- [PS-11] Complete backend regression coverage for auth, bookings, roles and API
- [NO-REF] Add frontend decisions, contracts, task specs and implementation skill for booking
- [PS-30] Add student free start times for a chosen or any available physio
- [PS-31] Add available equipment endpoint for student booking
- [NO-REF] Add task spec to enforce the clinic start-time grid on student bookings
- [PS-19] Connect student booking and appointment pages to the backend

### Changed

- [PS-25] Improve Claude PR review prompt with inline comments and allowed tools
- [NO-REF] Update README setup, database and test instructions
- [NO-REF] Replace the Avocoding plugin block in CLAUDE.md with project rules and disable it here
- [PS-29] Fix student appointments at 30 minutes and compute the end time in the backend
- [PS-32] Allow student bookings without choosing a physiotherapist
- [NO-REF] Reject student bookings that start outside the clinic 30-minute grid

### Security

- [PS-10] Protect sessions, forms and private routes with validation and request limits
