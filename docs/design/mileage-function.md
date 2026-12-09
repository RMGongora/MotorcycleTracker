# Mileage function design

## Layers
- **Web layer:** turns form text into numbers, shows error messages, and asks
  "Is this KM ran?" when the validator rejects a lower odometer.
- **Service layer:** finds the previous fill-up, converts KM ran to an
  odometer value, and sets the baseline flag.
- **Mileage function:** pure arithmetic. No database, no web code.

## Signature
calculate_mileage(new_odometer, previous_odometer, liters, is_baseline=False)
-> float | None

- previous_odometer is None when there is no earlier fill-up.
- Returns None for a baseline entry. Never returns zero.

## Baseline rule
An entry is a baseline if previous_odometer is None or is_baseline is True.

| previous odometer | is_baseline | result |
|---|---|---|
| none | false | None |
| none | true | None |
| value | false | mileage |
| value | true | None |

## Calculation
km_ran = new_odometer - previous_odometer
mileage = km_ran / liters
Rounding happens when displaying (2 decimal places), not in the function.

## Validation (one function, called by calculate_mileage)
Raises an error with a clear message when:
- liters is zero or negative
- new_odometer is equal to or lower than previous_odometer (when one exists)

The web layer catches the error. For a lower odometer it asks "Is this KM
ran?" and, if yes, the service converts it before calling again.

## Tests (each is a sentence describing behavior)
1. Normal case: 10,000 to 10,150 with 3.5 L gives about 42.86.
2. No previous odometer returns None.
3. is_baseline with a previous odometer returns None.
4. Zero liters is rejected.
5. Negative liters is rejected.
6. A lower new odometer is rejected.
7. An equal new odometer is rejected.
8. KM-ran conversion: previous 10,000 plus 150 gives an odometer of 10,150.