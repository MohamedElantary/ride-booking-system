# Wassal — Ride-Sharing Platform 

A full ride-sharing platform built with Laravel 12: passengers request rides, drivers publish trips and get matched, and an admin panel runs the operation. Includes a REST API secured with Sanctum and real-time updates over WebSockets.

> Personal project — built to production shape, not a tutorial clone.

## Features

**For passengers**
- Register, log in and manage a profile
- Create a trip request with pickup, destination and passenger count
- Get matched to available trips and accept or reject a match
- Track trip status and chat with the driver in real time
- Pay through the Paymob payment gateway

**For drivers**
- Add and manage vehicles
- Publish trips with route, seats and departure time
- Receive and accept ride matches
- See passengers on each trip

**Admin panel (Filament)**
- Manage users, vehicles, trips and trip passengers
- Stats overview and a revenue chart
- Role-based access (admin / driver / passenger)

**API**
- `POST /api/register`, `POST /api/login`, `GET /api/me`, `POST /api/logout` (Sanctum tokens)
- `apiResource /api/vehicle`, `/api/trip`, `/api/trips-requests`
- `POST /api/trip-requests/{tripRequest}/matches/generate` — build candidate matches
- `POST /api/trip-requests/{tripRequest}/matches/{rideMatch}/accept` and `/reject`

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | PHP 8.2, Laravel 12 |
| Auth | Laravel Breeze (web), Laravel Sanctum (API) |
| Admin | Filament 5 |
| Database | MySQL |
| Real time | Pusher (broadcast events: match created, match accepted, message sent) |
| Payments | Paymob |
| Frontend | Blade, Tailwind CSS |
| Tests | Pest |

## Getting started

```bash
git clone https://github.com/MohamedElantary/ride-booking-system.git
cd ride-booking-system

composer install
cp .env.example .env
php artisan key:generate

# set your database in .env, then
php artisan migrate --seed

npm install && npm run dev
php artisan serve
```

Add your Pusher credentials and Paymob keys to `.env` to enable real-time updates and payments.

## Project structure

```
app/
├── Enums/Role.php              # admin / driver / passenger
├── Events/                     # MatchCreated, MatchAccepted, MessageSent
├── Filament/                   # admin resources and dashboard widgets
├── Http/Controllers/Api/       # Sanctum-protected API
├── Http/Controllers/Web/       # web flows: trips, matching, chat, payments
├── Models/
└── Services/PaymobService.php  # payment gateway integration
```

## Screenshots

<!-- Add 3-5 screenshots here: the trip list, a match in progress, the chat, and the admin dashboard.
     Drag the images into the GitHub editor and they upload automatically. -->

## What I would improve next

- Live driver location on a map
- Automated test coverage for the matching and payment flows
- Trip cancellation and refund handling
