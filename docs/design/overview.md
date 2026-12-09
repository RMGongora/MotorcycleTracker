# Motorcycle Tracker: Overview

## 1. Purpose
Automate the bookkeeping for my motorcycle: keep a history of what it has been
through and how much I have spent over my ownership, with fewer manual-entry
errors than a spreadsheet. Core goals: fuel mileage calculation, maintenance
reminders (oil and filters), and a list of modifications.
- Milestone 1 uses typed input. Photo input (OCR) comes in a later milestone.
- Fill-ups and maintenance records both carry a cost, to support total spend.

## 2. Full-tank rule and mileage formula
Fill the tank to full, ride, then fill to full again. The distance between the
two readings, divided by the liters added at the second fill-up, is the real
fuel consumption.

    mileage = (this odometer - previous fill-up's odometer) / liters added now

- Odometer is recorded only at fill-ups, not at the start of rides.
- Only full-tank fill-ups are supported. The entry form requires the user to
  confirm "I filled the tank to full."
- **Baseline entries:** the first fill-up, and any fill-up after a missed one,
  show N/A for mileage (null, never zero). They anchor the next calculation.
- Averages skip baseline entries.
- The user may enter distance ridden (KM ran) instead of an odometer reading.
  The system converts it: odometer = previous odometer + KM ran, and stores an
  ordinary odometer reading.
- A baseline is set only through an explicit action on the bike ("Forgot to log
  a fill-up" / "Set baseline"), never a checkbox on every entry.

## 3. Ownership
Hierarchy: User -> Garage -> Bike.
- A user can read and write only their own garage and bikes.
- Authentication: username and password, then a PIN as a second login step to
  access the garage and bikes.
- The Garage is the record of my bikes over time: when I got each one and
  whether I still have it.

## 4. Core flow
**One-time setup**
1. The user creates a garage.
2. The user adds a bike: make, model, and initial odometer. The initial
   odometer is a one-time fact and never changes.
3. The user enters the last oil change (date and odometer) as the first
   maintenance record.

**Fill-up loop (repeated)**
1. The user fills the tank to full.
2. The user enters the odometer reading and liters added (typed in Milestone 1)
   and confirms the tank was filled to full.
3. The system validates the entry: liters must be greater than zero, and the
   odometer must be greater than the previous reading. A lower odometer
   triggers the question "Is this the distance ridden (KM ran)?" If yes, the
   system computes odometer = previous odometer + KM ran.
4. The system finds the previous fill-up for that bike.
5. The system calculates mileage using the formula above. For a baseline
   entry it saves the reading and shows N/A.
6. The system saves the reading as a new record. Nothing is overwritten.
   The bike's current odometer is the latest reading in its history (the
   initial odometer if there are no fill-ups yet).

## 5. Scope by milestone
| Milestone | Included | Not yet |
|---|---|---|
| 1 | Bikes, fill-ups, typed input, validation, KM-ran conversion, mileage calculation, tests | Photos, auth, UI  (the confirm prompt arrives with web pages in Milestone 2) |
| 2 | Web pages, ownership checks | Real login |
| 3 | Maintenance records and due-date logic | Notification delivery |
| 4 | Photo input (OCR) with a confirm screen | |
| Later | Notifications, mods list, auth | See section 7 |

## 6. Decisions
- Store absolute odometer readings, one row per fill-up. History is kept
  because the mileage formula and spend tracking need it. KM-ran entry would
  convert to an odometer value on save.
- Partial fills are rejected. A partial fill cannot measure fuel burned.
- A missed fill-up is never guessed. The entry after the gap shows N/A for
  mileage and becomes the new baseline, the same rule as the first fill-up.
- The PIN is a second login step after username and password.
- Milestone 1 runs on my own machine. Exposing a home network is risky.
  GitHub stores the code but cannot run the backend, so it is not the host.
- KM-ran entry is part of Milestone 1, converted to an odometer value on save.
- The baseline flag is set by an explicit user action, not per entry.
- Invalid input (zero or negative liters, an odometer that is equal to or lower
  than the previous one) is rejected with a clear message.

## 7. Open questions
- Numeric type for liters: Decimal or float? Decide when writing the models.
- Average with no real values (every entry is a baseline): what does it
  return? Decide before writing the average.
- Current odometer is derived from the latest reading. Confirm this, or store
  it on the bike and update it in one transaction with the fill-up.
- Hosting for multiple users is decided later.

## 8. Future ideas (after Milestone 1)
- Plausibility warning for unusually high mileage
- Audit trail for edited readings
- Map of preferred gas stations
- Fuel price advisory
- Recommended parts for maintenance
- Frequent routes, and road, flood, and traffic data
- Live location sharing with a partner
- 3D model of installed mods


