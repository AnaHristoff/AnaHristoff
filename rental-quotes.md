# Quoting equipment rentals

A stage can be free on the day of an event and still be impossible to deliver. The previous booking might leave too little time to dismantle it, move it and set it up again.

I designed a rental tool around two questions. How much will the job cost? Can the business supply the equipment in time?

## From a request to a quote

The React form collects the equipment type, measurements, rental dates and travel distance. It calls two endpoints.

| Endpoint | Responsibility |
| --- | --- |
| `POST /quotes` | Validate the request with Zod and apply pricing, assembly and transport rules. |
| `GET /availability` | Read inventory and bookings from DynamoDB and calculate how many units are available for the requested period. |

I chose a TypeScript monorepo with separate packages for the internal app, public site, API, business rules and AWS infrastructure. The Node.js handlers run on Lambda behind API Gateway. Keeping the calculations in a separate package lets me test date and pricing rules without a browser or AWS account.

## Two edge cases

**A weekend spans two dates.** A rental covering Saturday and Sunday should count as one weekend. A rental starting on Sunday still touches that weekend. The pricing logic checks whether the preceding Saturday was already included.

**Two bookings can be too close together.** The current availability endpoint uses a conservative four-day turnaround because it lacks reliable travel times between bookings. That can rule out a nearby job the team could actually handle. To evaluate the rule, I would compare the rejected requests with actual turnaround times by route.

## Limits and next steps

The current handler scans product and booking tables and filters the results in application code. It reads a single page from each scan. Later pages could contain bookings that affect availability. I would test that scenario first, add pagination, then evaluate an index for queries by equipment type and date.

I defined the product requirements, business rules and architecture and chose the stack. AI agents generated most of the implementation under my direction. This is a design walkthrough of a private project.
