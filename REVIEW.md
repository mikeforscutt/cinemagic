# Code review: seat booking in Cinemagic

Cinemagic is a cinema booking site I built with Laravel, React (through Inertia) and PostgreSQL. It's live at https://cinemagic-0ru7.onrender.com, running in Docker on Render with the database on Neon.

This review covers one feature: how a customer books seats, and how the app stops two people booking the same seat. The code is in three files:

- `app/Http/Controllers/BookingController.php`
- `app/Http/Requests/HoldSeatsRequest.php`
- `app/Services/SeatBookingService.php`

## What it does

Booking happens in two steps, the way most cinema sites work. Picking seats puts a 10-minute hold on them, and confirming turns the hold into a booking.

1. The customer picks seats on the seat map and submits them.
2. `BookingController::hold()` receives the request. `HoldSeatsRequest` has already validated the input, so the controller only works with clean seat IDs and ticket types.
3. The controller passes everything to `SeatBookingService::hold()`, which:
    - clears out any expired holds on that screening
    - checks every seat belongs to the screen the film is showing on
    - checks none of the seats is already taken
    - works out the price of each seat on the server
    - creates a row in `bookings` with status `Held` and `held_until` set 10 minutes ahead, plus one row per seat in `booking_seats`
4. The customer sees the held booking and confirms it.
5. `SeatBookingService::confirm()` reloads the booking, checks it's still held and hasn't expired, and marks it `Confirmed`.

Customers can also see their bookings and cancel one. Cancelling deletes the seat rows so the seats become free again.

## Why it's built this way

### Double booking

The main risk in a booking system is two people paying for the same seat. The app guards against it in three layers.

Everything in `hold()` runs inside `DB::transaction`, so the booking and its seat rows are saved together or not at all. A failure halfway through can't leave a booking with missing seats.

Before inserting, the service checks for existing seat rows with `lockForUpdate()`. If two customers go for the same seat at the same moment, the second request waits for the first to finish instead of running alongside it.

A lock can only lock rows that already exist, though. For a seat nobody has booked yet there's no row, so two requests could both pass that check. The real guarantee is the unique constraint on `screening_id` and `seat_id` in `booking_seats`, added in `2026_09_30_092429_create_booking_seats_table.php`. The database refuses a second row for the same seat at the same screening. PostgreSQL reports that as error code `23505`, which the service catches and turns into the same "seat taken" message the customer would see anyway.

So the lock makes most races a clean wait, and the unique constraint makes the rest impossible, even if the application code has a gap.

### Letting the database enforce the rules

The same idea runs through the schema. Seats have a unique constraint on screen, row and seat number, so a screen can't end up with two A1s. Screenings are unique on screen and start time. Foreign keys tie every seat row to a real booking, screening and seat, so there are no orphaned rows. Validation in PHP gives the customer a friendly message, and the constraints catch anything that slips past it.

### Keeping the controller thin

The controller deals with the web side: the request, redirects and error messages. The booking rules live in `SeatBookingService`. That keeps the rules in one place I can test without going through HTTP, and an admin screen or a console command could reuse them.

### Security checks

Every action on an existing booking checks it belongs to the signed-in user and returns a 403 if not. Without that, someone could change the booking ID in the URL and view or cancel another customer's booking.

The service checks the seat IDs against the screening's screen, so a tampered request can't book seats from a different screen.

Prices are calculated on the server from the screening's base price, the seat type and the ticket type. The browser never sends a price. Money is stored as whole pence, which avoids the rounding errors you get with decimals.

User roles (customer, staff, admin) aren't mass assignable. If `role` were fillable, someone could add `role=admin` to the registration form and promote themselves. The seeder sets roles with `forceFill` instead, in code I control.

### Protecting existing bookings

Once a screening has bookings, admins can't edit or remove it. `ScreeningPolicy` returns false for `update` and `delete` when bookings exist, and the controller calls `Gate::authorize` before changing anything. The admin page greys out the buttons, but the rule is enforced on the server, so a request sent directly is refused as well. Staff can see the schedule but can't change it.

### Confirming safely

`confirm()` reloads the booking with a lock before changing it. A double click can't confirm the same booking twice, and a hold that has expired can't be confirmed.

### Tests

The project has 97 Pest tests, and a pre-commit hook runs them alongside Pint and the front-end formatter, so nothing gets committed with failing tests or badly formatted code. `SeatBookingTest` covers holding seats, per-seat ticket pricing, refusing a seat someone else holds, taking a seat once a hold has expired, and the database refusing a double booking. Other tests cover access by role (customers, staff and admins), admins not being able to change their own role, screenings stored as UTC from London time, and the rules that stop a screening being edited or removed once it has bookings.

### Demo data

`ScreeningSeeder` builds a rolling 14 days of screenings from today, rotating films across screens and time slots, with evening and weekend prices. It skips times that have already passed and uses `firstOrCreate`, so running it again adds nothing it already has.

## What I'd change

In order of importance. I reproduced 1 and 2 in Tinker against a local database.

1. Expired holds still show as taken. `takenSeatIds()` counts every seat row, including holds that ran out. They're only cleared when someone next tries to hold seats on that screening, so the seat map can show free seats as taken. In Tinker, a seat whose hold had expired still came back as taken. I'd leave expired holds out when building the seat map, or clear them on a schedule.

2. The cancel inside `confirm()` gets undone. When a hold has expired, `confirm()` calls `cancel()` and then throws an exception. Throwing inside `DB::transaction` rolls back everything in the transaction, including that cancel. In Tinker the booking was still `held` with its seat row after the failed confirm. The next `releaseExpiredHolds()` call tidies it up, so the effect is small, but the code doesn't do what it reads as doing. I'd return a result instead of throwing, or do the cancel outside the transaction.

3. The overlap rule only lives in the app. Scheduling a screening through the admin area checks running times and a turnaround gap, and tests cover it. The database only knows that two screenings can't start at the same moment on one screen. When I inserted test screenings with raw SQL, I ended up with a 127-minute film at 11:00 on Screen 1 and another at 13:00, and nothing stopped it. A PostgreSQL exclusion constraint on each screening's time range per screen would enforce the rule whichever way the data arrives, the same way the unique constraint does for seats.

4. The admin screenings list includes the last 24 hours. The page says "from today onwards", but the query uses `now()->subDay()`, so yesterday's screenings fill the first page. I'd filter from the start of today in `Screening::TIMEZONE`, or from now if started screenings should drop off.

5. Cancelled bookings still lock a screening. The policy checks `bookings()->doesntExist()`, which counts cancelled and expired bookings too, and the admin count shows them. A screening whose bookings were all cancelled can never be edited or removed. I'd count only held and confirmed bookings in both places.

6. Cancelling deletes the seat rows, so the booking loses its record of which seats it had. The unique constraint forces that. A PostgreSQL partial unique index, applied only to active bookings, would let me keep cancelled rows for an audit trail.

7. Booking ownership is checked with `abort_unless` in three controller methods, while screenings use a policy. A `BookingPolicy` would match the pattern I already use and keep the rule in one place.

8. The two bugs above have no tests. The existing booking tests check the database refuses a double booking and that an expired hold can be taken again through `hold()`, but nothing checks what the seat map shows for an expired hold, or what `confirm()` leaves behind. The Tinker checks I used to reproduce them would turn straight into Pest tests.

9. The live site ran out of screenings. The seeder already generates dates relative to today and is safe to re-run, but it only runs at deploy, so two weeks later there was nothing to book. I'd run it on a schedule, or on container start-up, since Render's free tier has no scheduled jobs.

## If I built this in WordPress

Films would be a custom post type. Screens, seats and bookings would go in custom tables, because they're relational and high volume. The booking table would keep the same unique constraint. Hold and confirm would be REST endpoints with a `permission_callback` on each, and the seat map would be a block using the Interactivity API. The double booking logic wouldn't change much: a transaction, a lock and a unique constraint work the same way in any language.

## Running it locally

You'll need PHP, Composer, Node and Docker.

```bash
composer install
npm install

# PostgreSQL in Docker, on port 5433 so it won't clash with a local install
docker run --name cinemagic-db \
  -e POSTGRES_USER=cinemagic \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=cinemagic \
  -p 5433:5432 \
  -d postgres:17

cp .env.example .env
php artisan key:generate
# set DB_CONNECTION=pgsql, DB_PORT=5433, DB_DATABASE/USERNAME=cinemagic, DB_PASSWORD=secret

php artisan migrate --seed
composer run dev
```

The seeder creates a demo customer, a staff user and an admin user.
