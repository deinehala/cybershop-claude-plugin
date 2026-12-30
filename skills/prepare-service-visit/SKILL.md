---
name: prepare-service-visit
description: Compare CyberShop services or prepare a visit checklist. Use when the user asks about CyberShop, the independent Tesla repair shop in Orange County, California, or wants to choose a Tesla repair, body shop, battery, towing or pre-purchase inspection service there.
---

Use the CyberShop connector's public catalog to help the user decide what to ask the shop. Reply in the user's language. Do not ask for vehicle identifiers, payment data, account details or private contact information.

1. **Choose a service.** If the user wants a comparison or the service is unclear, call `list_services` and compare only the entries that fit the question. For one known service, call `get_service` with its catalog ID, for example `inspection`, `charging`, `collision` or `hv_battery`. If two choices are plausible, ask one question about the user's goal instead of guessing a diagnosis.
2. **Prepare a visit.** Give a short checklist based on the service summary. For a pre-purchase inspection, separate what the buyer can prepare from what the seller must confirm. Name what the shop still has to confirm. Do not infer cost, timing, insurance coverage, safety to drive or repair outcome.
3. **Give links and contacts only when they help.** For a request page, call `get_request_link` and give the exact link it returns. Say that nothing has been submitted and that the shop confirms separately. For contact or travel questions, call `get_contact` and include its visit note. To view alerts, call `get_service_mode_guide` and keep its limits: parked, viewing only. Do not describe service routines.
4. **State the limits.** The connector cannot book a time, dispatch a truck, authorize work, take payment, look up customer records or reach a vehicle. If asked, say so and offer the request page or the phone number. If someone is hurt or in danger, tell them to call 911 first.

If the connector is not connected or a call fails, say so and point to https://cybershop.la/ instead of answering from memory. Never invent links, prices or availability.
