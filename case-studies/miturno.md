# MiTurno — case study

[Español](miturno.es.md) · **[Get it on Google Play](https://play.google.com/store/apps/details?id=pe.centrodesalud.rolturnos)** · Source code is private; screenshots use sample data.

<img src="media/miturno-portada.png" alt="MiTurno">

## Context

A primary-care health facility plans its staff rosters month by month in spreadsheets. Shift changes, leave requests, compensations and official commissions are handled on paper forms that need signatures, and staff rely on shared copies to check their own schedule. MiTurno brings the roster and those requests into one application that every staff member can open on their phone.

## Video

[<img src="media/miturno-presentacion.jpg" width="640" alt="MiTurno presentation video (Spanish, 1:51)">](https://cdn.jsdelivr.net/gh/alberth-arias/alberth-arias@27bbbb80e5e7f2017686dcbcf93e3bcfc1d67465/case-studies/media/miturno-presentacion.mp4)

Presentation video in Spanish, 1 min 51 s.

## What it does

- **Monthly roster** by service and person, with the facility's shift codes, working hours per month and a separate schedule for administrative staff by contract type.
- **Requests and approvals** for shift changes, compensations, leave and commissions, with PDF forms generated from the request and an approval flow by role.
- **Counters per person** of what each staff member has used this month, including items still to be formalised on paper.
- **Excel import and export**, so the roster can still be prepared in the spreadsheet the team already uses.
- **Voice assistant** that answers schedule questions ("when is my next night shift?"). It never sends or approves anything.
- **Contract history**, so a staff transfer between contract types applies from a given month without rewriting past months.

## Screens

<p><img src="media/miturno-mi-rol.png" width="190" alt="My roster">&nbsp;<img src="media/miturno-rol-del-area.png" width="190" alt="Area roster">&nbsp;<img src="media/miturno-papeletas.png" width="190" alt="New leave form">&nbsp;<img src="media/miturno-asistente.png" width="190" alt="Voice assistant">&nbsp;</p>

My roster · area roster · leave form · voice assistant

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

Published on [Google Play](https://play.google.com/store/apps/details?id=pe.centrodesalud.rolturnos) in December 2026, after closed testing with real users. The web version runs in any browser, including on iPhone.

## My role

Sole developer: requirements with the staff and supervisors, design, development, testing, deployment and support.
