<p align="center"><img src="images/icon.png" width="120" alt="Qlean logo"></p>

<h1 align="center">Qlean</h1>

<p align="center">On-demand laundry, dry cleaning and carwash app for customers, drivers, laundry partners and platform admins.</p>

<p align="center"><img src="images/promo.gif" width="300" alt="Qlean walkthrough"></p>

**[Live demo](https://qlean.my.id)**

## Overview

Qlean is a Flutter app backed by Supabase. A single app serves four roles, each with its own dashboard. Customers book a service, choose a pickup slot and pay. Drivers accept pickups and update order status. Partners manage their queue and earnings, and admins watch the whole platform.

## Features

- **Four roles in one app**: customer, driver, laundry partner and admin. Admin access is granted by the server and cannot be self-assigned.
- **Booking flow**: service catalog, item picker, pickup date, time slot and address, cart, promo codes, order tracking and reviews.
- **Express orders**: same-day laundry, dry cleaning and carwash with a dynamic price estimate.
- **Wallet**: balance, store credit, loyalty points, saved cards and withdrawals.
- **Driver tools**: incoming requests with accept/reject, task details and status updates that notify the customer.
- **Admin dashboard**: order and revenue stats, weekly revenue chart, recent orders and user list.
- **Live maps**: Mapbox maps for nearby partners and driver tracking on Android and iOS.
- **Split payments**: DOKU split-payment flow with a 0.8% platform fee.

## Screenshots

| Onboarding | Customer home | Express services |
|---|---|---|
| <img src="images/previews/preview-1.png" width="240"> | <img src="images/previews/preview-2.png" width="240"> | <img src="images/previews/preview-3.png" width="240"> |

| Wallet | Driver dashboard | Admin dashboard |
|---|---|---|
| <img src="images/previews/preview-4.png" width="240"> | <img src="images/previews/preview-5.png" width="240"> | <img src="images/previews/preview-6.png" width="240"> |

Screenshots come from the web demo build, which runs on bundled sample data (no live backend), so names, balances and orders are examples.

## Tech stack

Flutter · Dart · Provider · Supabase (Auth, Postgres) · Mapbox Maps SDK · Firebase Cloud Messaging · DOKU payments

Platforms: Android, iOS and web.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a private repository. This repository is a public showcase only.

© 2026 Alvin Ahmad. All rights reserved.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>
