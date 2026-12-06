# MiTurno — case study

[Español](miturno.es.md) · Source code is private. This page describes the product without institutional data.

## Context

A primary-care health facility plans its staff rosters month by month in spreadsheets. Shift changes, leave requests, compensations and official commissions are handled on paper forms that need signatures, and staff rely on shared copies to check their own schedule. MiTurno brings the roster and those requests into one application that every staff member can open on their phone.

## What it does

- **Monthly roster** by service and person, with the facility's shift codes, working hours per month and a separate schedule for administrative staff by contract type.
- **Requests and approvals** for shift changes, compensations, leave and commissions, with PDF forms generated from the request and an approval flow by role.
- **Counters per person** of what each staff member has used this month, including items still to be formalised on paper.
- **Excel import and export**, so the roster can still be prepared in the spreadsheet the team already uses.
- **Voice assistant** that answers schedule questions ("when is my next night shift?"). It never sends or approves anything.
- **Contract history**, so a staff transfer between contract types applies from a given month without rewriting past months.

## Architecture

```mermaid
flowchart LR
  W["PWA<br/>(browser, installable)"] --> FB["Firebase<br/>Authentication · Firestore · Hosting"]
  A["Android app<br/>(Capacitor)"] --> FB
  FB --- R["Security rules by role<br/>staff · supervisor · administrator"]
```

- Plain JavaScript single-page app, installable as a PWA with an offline cache.
- Firebase Authentication with Google sign-in; Firestore as the database; Firebase Hosting.
- The Android app wraps the same web build with Capacitor and is distributed through Google Play.
- Spreadsheet and PDF libraries load only when the user exports, which cut start-up time from 4.7 s to 2.7 s in a throttled test (slow network and CPU).

## Privacy decisions

- Only the data the roster needs is stored. Phone numbers, health conditions and dates of birth are not collected.
- Identity document and professional registration numbers live only in records restricted to supervisors.
- No personal data is sent to external AI services; the voice assistant works on the roster already loaded in the app.
- Only the administrator can suspend or reactivate the application.

## Status

In use as a pilot. The Android app completed Google Play's closed testing with real users and is in review for production (December 2026).

## My role

Sole developer: requirements with the staff and supervisors, design, development, testing, deployment and support.
