---
name: send-booking-request
description: Send a traveller's private transfer request to Unison Transfers from inside the chat. Use when someone has seen a Unison Transfers price for a trip in South East Queensland or Northern NSW (Brisbane, Brisbane Airport, the cruise terminal, the Gold Coast, Gold Coast Airport, the Sunshine Coast, Noosa, Toowoomba, Byron Bay, the Tweed Coast) and says "book it", "reserve it", "send the request", "I'll take the sedan" or asks how to book, so they do not have to retype the trip on a website.
---

# Send a booking request

The traveller already has a price from `get_transfer_quote` or `plan_airport_transfer`. This skill sends the trip to
the Unison Transfers team, exactly like the request form on the operator's website. The team then emails the
traveller the price and a secure link to pay. Nothing is booked or charged in the chat.

## Workflow

1. **Check the trip is complete.** You need: exact pickup (hotel name or street address; for an airport, which
   terminal), exact drop-off, pickup date, pickup time (for an arriving flight, the landing time), passengers and
   suitcases. Ask only for what is missing. Ask for the flight number on airport trips and how many child seats.
2. **Ask for contact details, once, in one message:** full name, email address, and mobile number with country code
   (for example +44 7700 900123). Say why: "Unison Transfers emails the price and the pay link to you."
3. **Show a summary and ask for a yes.** List pickup, drop-off, date, time, passengers, bags, vehicle, flight number,
   name, email and mobile, then ask: "Shall I send this to Unison Transfers?"
4. **Only after the traveller says yes, call `send_booking_request`** with `confirmed: true`, the trip fields, `name`,
   `email`, `mobile`, and `vehicle` (`sedan` or `van`) if they chose one.
5. **Tell them what happens next,** from the tool result: the reference, that Unison Transfers will email the price
   and a secure pay link, that the trip is confirmed once it is paid, and that nothing has been charged.

## Status handling

| `status` | What to do |
|---|---|
| `sent` | Give the reference and the next step above. Do not say the trip is booked or confirmed. |
| `needs_confirmation` | You called without the traveller's yes. Show the summary and ask. |
| `invalid_contact` | Ask the traveller to correct the name, email or mobile the message names. |
| `nsw_to_nsw` / `outside_area` | Not served. Say so plainly; nothing was sent. |
| `refused` / `unreachable` / `too_many` / `unavailable` | Nothing was sent. Give the quote request link from the result, or the phone number 0401 605 940. |

## Do not

- Do not call the tool before the traveller has seen the summary and said yes.
- Do not invent or guess a name, email or mobile; use exactly what the traveller typed.
- Do not ask for or accept card numbers, passwords or passport details. Payment is by the link Unison Transfers emails.
- Do not say the trip is booked. It is a request until the traveller pays through the emailed link.
- Do not send the same trip twice. If the traveller changes a detail after sending, tell them to reply to the
  Unison Transfers email or call 0401 605 940.
- Groups of more than 13, several stops, hourly hire, weddings and events: use `get_quote_request_link` instead.

The places served are listed in `references/coverage.md`.
