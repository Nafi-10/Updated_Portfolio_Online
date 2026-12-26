# Case Diary — Legal Case Management

*One clear workspace for cases, hearings, documents, and the work that comes next.*

**Written by:** MD Kazi Jawadul Islam  
**Category:** Software & Legal Systems · 3 min read

Case details are easily scattered across notes, calendars, files, and conversations. Case Diary explores how advocates and law chambers in Bangladesh could keep that work in one place and see what needs attention next.

The project is a browser-based frontend demonstration. Its sample records are for illustration only; it is not a production legal-record system and does not give legal advice.

## 1. A view of what is next

The dashboard brings together upcoming hearings, case summaries, a calendar, and pending tasks. Cases can be created, edited, searched, filtered, sorted, and archived, with hearing updates added to each case history.

Calendar views cover the month, week, and day, and link back to the related case. Reminders and tasks can be created and marked complete.

## 2. Documents, reports, and teamwork

Sample documents can be uploaded, checked by type and size, previewed where supported, and downloaded again. Reports are calculated from the current workspace records and can be exported as JSON; case lists can be exported as CSV.

Team screens preview invitations, roles, case access, and seat limits. Subscription plans are demonstrated without collecting any payment.

## 3. English and Bangla

Users can switch between English and Bangla across navigation, forms, validation, reports, and section guides. Changing the language keeps drafts in place, and legal records stay exactly as they were typed.

## 4. How the prototype is structured

The interface uses React, TypeScript, and Vite. Records and uploaded files are saved in the browser through IndexedDB, behind a storage adapter that could later be replaced by a server. Component tests use Vitest and React Testing Library, and end-to-end journeys use Playwright.

## 5. The path beyond the prototype

A PostgreSQL schema with migrations and row-level security is included, but the frontend is not yet connected to it. Production use would need real authentication, a backend API, server-enforced permissions, private file storage, backups, notification delivery, and payment integration.
