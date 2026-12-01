---
name: send-booking-request
description: Send a private transfer booking request to Unison Transfers after the traveller has seen a price and asks to book. Use when someone in South East Queensland or Northern NSW says "book it", "reserve it" or "send the request" for a transfer that was priced with get_transfer_quote or plan_airport_transfer.
---

# Send a booking request

Sends the priced trip to the Unison Transfers team, the same as the request form on the operator's website. The team
emails the traveller the price and a secure payment link. Nothing is charged in the chat.

## Workflow

1. Make sure the trip has an exact pickup and drop-off, a date, a pickup time, passengers and suitcases. Ask only for
   what is missing.
2. Ask the traveller for their full name, email address and mobile number with country code.
3. Show a short summary of the trip and the contact details and ask: "Shall I send this to Unison Transfers?"
4. After the traveller says yes, call `send_booking_request` with `confirmed: true`.
5. Give the reference from the result and say that Unison Transfers will email the price and a payment link, and that
   the trip is confirmed once it is paid.

## Results

- `sent`: give the reference. Say it is a request, not a confirmed booking.
- `needs_confirmation`: show the summary and ask the traveller first.
- `invalid_contact`: ask the traveller to correct the detail named in the message.
- Any other status: nothing was sent. Give the quote request link from the result or the phone number 0401 605 940.

## Rules

- Call the tool only after the traveller confirms.
- Use the name, email and mobile exactly as the traveller typed them.
- Never ask for card numbers or passwords.
- For groups larger than 13, several stops, hourly hire, weddings or events, use `get_quote_request_link`.
