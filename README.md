# StayPaw

**Good days. Happy stays.**

A mobile-first pet boarding and daycare demo built with **Expo, React Native and TypeScript**. Plan a stay, sign the agreement on the phone, see which room is free each night and follow the little care moments.

### [Open the interactive demo →](https://pushpendramishra35.github.io/staypaw-demo/)

<p>
  <img src="docs/screenshots/mobile-home.jpg" width="250" alt="StayPaw phone home with a tactile pet diorama" />
  <img src="docs/screenshots/mobile-booking.jpg" width="250" alt="StayPaw booking with a holiday price" />
  <img src="docs/screenshots/mobile-agreement.jpg" width="250" alt="Signing the care agreement on a phone" />
</p>

![Room calendar: who is in which room each night](docs/screenshots/rooms-desktop.jpg)

![StayPaw manager dashboard](docs/screenshots/manager-desktop.jpg)

## What it does

- **Vaccination dates** stop a booking that runs past them, and are checked again at arrival.
- **Feeding, medicine and emergency contact notes** are there for the care team during the stay.
- **The care agreement** is signed on the phone, with a finger or a typed name. Check-in waits for it.
- **Reminders** the day before arrival and before a vaccination runs out, shown as samples. Nothing is sent.
- **Room calendar** with free rooms per night. Staff can move a guest to another room.
- **Prices** for holidays, a second pet from the same family, and daycare day passes.

## Try every perspective

- **Customer:** add a pet, reserve boarding/daycare, confirm a test deposit, sign the agreement, follow the timeline and settle the balance.
- **Care team:** review eligibility, check in with a QR/code, save an offline care draft, publish it after reconnecting and verify pickup.
- **Manager:** see the room calendar, review reservations, and set capacity, rates, holidays and passes.
- **Recovery:** failed payments, expired holds, late results, partial refunds and test-notification retries have visible states.

Use the avatar menu to switch profiles. Each browser gets its own saved workspace. The demo lab explains the flow and provides a confirmed reset.

## Design and implementation

Cream, pine, sage and peach surfaces; Manrope typography; a lightweight 3D pet diorama; original Lottie confirmation; responsive sheets; photo timelines; reduced-motion support. This browser demo is exported from the Expo application.

The development monorepo, native paths, SQLite API and tests are **private**. This public repository contains compiled web assets, screenshots, deployment configuration and dependency notices. Client-side JavaScript is always inspectable.

## Test-only

All pets, documents, payments and notifications are synthetic. No real booking, charge, email or push is made. Use sample information. Saved browser data stays on that device and can be cleared by the browser; it is not a production account.

Native bundle export has been checked. Physical-device camera, GPU, SQLite and accessibility behaviour require device QA; this is not an APK or App Store/TestFlight release.

Copyright © 2026 Pushpendra Mishra. All rights reserved. Dependencies retain their respective licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
