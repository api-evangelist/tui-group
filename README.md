# TUI Group

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

TUI Group is the world's largest integrated leisure tourism business — a vertically integrated tour operator that owns the hotels, the cruise ships, the airlines and the retail brands it sells through, serving 34.7 million customers a year across tour operators in 18 countries. The United Kingdom is its largest single source market: TUI UK & Ireland and the UK-registered carrier TUI Airways sit at the centre of the group, alongside Marella Cruises, TUI Musement and the TUI Blue, Robinson and TUI Magic Life hotel brands. The group is domiciled in Hannover, Germany and listed on the Frankfurt MDAX, having ended its London primary listing in 2023. TUI sits at the supply end of the travel distribution chain rather than the intermediation end — it is the principal that creates package holidays, not a GDS or a channel manager — and it distributes chiefly through its own retail estate and websites, supplemented by B2B feeds to travel agents, OTAs and metasearch partners. On the API front TUI runs a real, publicly readable developer portal at developer.tui fronted by Apigee X, with 21 documented API products covering flight shopping and booking, departure control, packages, accommodation content, cruise and metasearch distribution. The documentation is genuinely open — base URLs, endpoints, auth flows, quota tiers, downloadable Postman collections and a public OpenAPI 3.0 document for every one of the 21 products (1,261 operations in total, served from the portal's Swagger UI) are all published without a login — but the runtime is not: every API product requires a partner-manager approval, most airline APIs additionally require a Navitaire New Skies agent profile and a production IP whitelist, and the TUI fly OTA API states plainly that step one is to conclude a contract. There is no self-serve key, no published developer terms of use (the portal's terms page is still unfilled lorem-ipsum placeholder text), no idempotency contract on any booking or payment operation, no status page, no event or webhook surface, and no documented bulk-export or data-portability operation for a departing partner.

**Areas:** Travel · United Kingdom · Aviation · Airlines · Tour Operator · Distribution · NDC · Hospitality · Hotels · Cruise · Booking · Packages

## TUI Group on APIs.io

Everything profiled for TUI Group is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/tui-group/](https://apis.io/providers/tui-group/)** — or go straight to one of the APIs or properties below.

### APIs (113)

- [TUI Group Account API](https://apis.io/apis/tui-group/tui-group-account-api/) — The account API from TUI Group — 5 operation(s) for account.
- [TUI Group Airline Profile API](https://apis.io/apis/tui-group/tui-group-airlineprofile-api/) — The AirlineProfile API from TUI Group — 2 operation(s) for airlineprofile.
- [TUI Group APIS Message API](https://apis.io/apis/tui-group/tui-group-apismessage-api/) — The apisMessage API from TUI Group — 1 operation(s) for apismessage.
- [TUI Group Apo API](https://apis.io/apis/tui-group/tui-group-apo-api/) — The apo API from TUI Group — 2 operation(s) for apo.
- [TUI Group Auth API](https://apis.io/apis/tui-group/tui-group-auth-api/) — The Auth API from TUI Group — 2 operation(s) for auth.
- [TUI Group Availability API](https://apis.io/apis/tui-group/tui-group-availability-api/) — The availability API from TUI Group — 6 operation(s) for availability.
- [TUI Group Bag Tag API](https://apis.io/apis/tui-group/tui-group-bagtag-api/) — The bagTag API from TUI Group — 1 operation(s) for bagtag.
- [TUI Group Boarding API](https://apis.io/apis/tui-group/tui-group-boarding-api/) — The boarding API from TUI Group — 5 operation(s) for boarding.
- [TUI Group Boarding Devices API](https://apis.io/apis/tui-group/tui-group-boardingdevices-api/) — The boardingDevices API from TUI Group — 1 operation(s) for boardingdevices.
- [TUI Group Booking/addons API](https://apis.io/apis/tui-group/tui-group-booking-addons-api/) — The booking/addons API from TUI Group — 3 operation(s) for booking/addons.
- [TUI Group Booking API](https://apis.io/apis/tui-group/tui-group-booking-api/) — The booking API from TUI Group — 53 operation(s) for booking.
- [TUI Group Booking/boardingpasses API](https://apis.io/apis/tui-group/tui-group-booking-boardingpasses-api/) — The booking/boardingpasses API from TUI Group — 4 operation(s) for booking/boardingpasses.
- [TUI Group Booking/checkin API](https://apis.io/apis/tui-group/tui-group-booking-checkin-api/) — The booking/checkin API from TUI Group — 10 operation(s) for booking/checkin.
- [TUI Group Booking/contacts API](https://apis.io/apis/tui-group/tui-group-booking-contacts-api/) — The booking/contacts API from TUI Group — 5 operation(s) for booking/contacts.
- [TUI Group Booking/history API](https://apis.io/apis/tui-group/tui-group-booking-history-api/) — The booking/history API from TUI Group — 9 operation(s) for booking/history.
- [TUI Group Booking/journeys API](https://apis.io/apis/tui-group/tui-group-booking-journeys-api/) — The booking/journeys API from TUI Group — 18 operation(s) for booking/journeys.
- [TUI Group Booking/passengers API](https://apis.io/apis/tui-group/tui-group-booking-passengers-api/) — The booking/passengers API from TUI Group — 50 operation(s) for booking/passengers.
- [TUI Group Booking/retrieve API](https://apis.io/apis/tui-group/tui-group-booking-retrieve-api/) — The booking/retrieve API from TUI Group — 5 operation(s) for booking/retrieve.
- [TUI Group Booking/seatmaps API](https://apis.io/apis/tui-group/tui-group-booking-seatmaps-api/) — The booking/seatmaps API from TUI Group — 3 operation(s) for booking/seatmaps.
- [TUI Group Booking/seats API](https://apis.io/apis/tui-group/tui-group-booking-seats-api/) — The booking/seats API from TUI Group — 8 operation(s) for booking/seats.
- [TUI Group Booking/segments API](https://apis.io/apis/tui-group/tui-group-booking-segments-api/) — The booking/segments API from TUI Group — 7 operation(s) for booking/segments.
- [TUI Group Booking/ssrs API](https://apis.io/apis/tui-group/tui-group-booking-ssrs-api/) — The booking/ssrs API from TUI Group — 12 operation(s) for booking/ssrs.
- [TUI Group Bundles API](https://apis.io/apis/tui-group/tui-group-bundles-api/) — The bundles API from TUI Group — 3 operation(s) for bundles.
- [TUI Group Check In Handler API](https://apis.io/apis/tui-group/tui-group-checkinhandler-api/) — The CheckInHandler API from TUI Group — 2 operation(s) for checkinhandler.
- [TUI Group Collection API](https://apis.io/apis/tui-group/tui-group-collection-api/) — The collection API from TUI Group — 3 operation(s) for collection.
- [TUI Group Configuration API](https://apis.io/apis/tui-group/tui-group-configuration-api/) — The configuration API from TUI Group — 1 operation(s) for configuration.
- [TUI Group Contacts API](https://apis.io/apis/tui-group/tui-group-contacts-api/) — The contacts API from TUI Group — 1 operation(s) for contacts.
- [TUI Group Contents API](https://apis.io/apis/tui-group/tui-group-contents-api/) — The contents API from TUI Group — 1 operation(s) for contents.
- [TUI Group Cruise Add a stay API](https://apis.io/apis/tui-group/tui-group-cruise-add-a-stay-api/) — The Cruise Add a stay API from TUI Group — 1 operation(s) for cruise add a stay.
- [TUI Group Cruise Alternate Cabin and Board Search API](https://apis.io/apis/tui-group/tui-group-cruise-alternate-cabin-and-board-search-api/) — The Cruise Alternate Cabin and Board Search API from TUI Group — 1 operation(s) for cruise alternate cabin and board search.
- [TUI Group Cruise Alternate Flight Variant Search API](https://apis.io/apis/tui-group/tui-group-cruise-alternate-flight-variant-search-api/) — The Cruise Alternate Flight Variant Search API from TUI Group — 1 operation(s) for cruise alternate flight variant search.
- [TUI Group Cruise Alternate Stay Variant Search API](https://apis.io/apis/tui-group/tui-group-cruise-alternate-stay-variant-search-api/) — The Cruise Alternate Stay Variant Search API from TUI Group — 1 operation(s) for cruise alternate stay variant search.
- [TUI Group Cruise Cabin availability API](https://apis.io/apis/tui-group/tui-group-cruise-cabin-availability-api/) — The Cruise Cabin availability API from TUI Group — 1 operation(s) for cruise cabin availability.
- [TUI Group Cruise Search API](https://apis.io/apis/tui-group/tui-group-cruise-search-api/) — The Cruise Search API from TUI Group — 1 operation(s) for cruise search.
- [TUI Group Cruise Unique Search API](https://apis.io/apis/tui-group/tui-group-cruise-unique-search-api/) — The Cruise Unique Search API from TUI Group — 1 operation(s) for cruise unique search.
- [TUI Group Currency API](https://apis.io/apis/tui-group/tui-group-currency-api/) — The currency API from TUI Group — 1 operation(s) for currency.
- [TUI Group Device Managers API](https://apis.io/apis/tui-group/tui-group-devicemanagers-api/) — The deviceManagers API from TUI Group — 1 operation(s) for devicemanagers.
- [TUI Group Disruption API](https://apis.io/apis/tui-group/tui-group-disruption-api/) — The disruption API from TUI Group — 5 operation(s) for disruption.
- [TUI Group Documents API](https://apis.io/apis/tui-group/tui-group-documents-api/) — The documents API from TUI Group — 2 operation(s) for documents.
- [TUI Group Download API](https://apis.io/apis/tui-group/tui-group-download-api/) — The download API from TUI Group — 2 operation(s) for download.
- [TUI Group Equipment API](https://apis.io/apis/tui-group/tui-group-equipment-api/) — The equipment API from TUI Group — 2 operation(s) for equipment.
- [TUI Group Flights API](https://apis.io/apis/tui-group/tui-group-flights-api/) — The Flights API from TUI Group — 1 operation(s) for flights.
- [TUI Group G7 content API](https://apis.io/apis/tui-group/tui-group-g7-content-api/) — The G7 content API from TUI Group — 1 operation(s) for g7 content.
- [TUI Group HolidayOffersController USL API](https://apis.io/apis/tui-group/tui-group-holidayofferscontroller-usl-api-api/) — The HolidayOffersController USL API API from TUI Group — 1 operation(s) for holidayofferscontroller usl api.
- [TUI Group Hotel Availability API](https://apis.io/apis/tui-group/tui-group-hotel-availability-api/) — Operations around hotel availability details
- [TUI Group Hotel Inventory API](https://apis.io/apis/tui-group/tui-group-hotel-inventory-api/) — Operations to manage hotel inventory related information
- [TUI Group Inventory API](https://apis.io/apis/tui-group/tui-group-inventory-api/) — The inventory API from TUI Group — 7 operation(s) for inventory.
- [TUI Group Legs API](https://apis.io/apis/tui-group/tui-group-legs-api/) — The legs API from TUI Group — 4 operation(s) for legs.
- [TUI Group Logs API](https://apis.io/apis/tui-group/tui-group-logs-api/) — The logs API from TUI Group — 2 operation(s) for logs.
- [TUI Group Manifest API](https://apis.io/apis/tui-group/tui-group-manifest-api/) — The manifest API from TUI Group — 11 operation(s) for manifest.
- [TUI Group Messages API](https://apis.io/apis/tui-group/tui-group-messages-api/) — The messages API from TUI Group — 5 operation(s) for messages.
- [TUI Group Ndc API](https://apis.io/apis/tui-group/tui-group-ndc-api/) — The Ndc API from TUI Group — 1 operation(s) for ndc.
- [TUI Group Offer Price API](https://apis.io/apis/tui-group/tui-group-offerprice-api/) — The OfferPrice API from TUI Group — 2 operation(s) for offerprice.
- [TUI Group Offers API](https://apis.io/apis/tui-group/tui-group-offers-api/) — Operations for retrieving holiday offers and availability
- [TUI Group One Time Travel Notifications API](https://apis.io/apis/tui-group/tui-group-onetimetravelnotifications-api/) — The oneTimeTravelNotifications API from TUI Group — 4 operation(s) for onetimetravelnotifications.
- [TUI Group Order Create API](https://apis.io/apis/tui-group/tui-group-ordercreate-api/) — The OrderCreate API from TUI Group — 2 operation(s) for ordercreate.
- [TUI Group Order Quote API](https://apis.io/apis/tui-group/tui-group-orderquote-api/) — The OrderQuote API from TUI Group — 2 operation(s) for orderquote.
- [TUI Group Order Reshop API](https://apis.io/apis/tui-group/tui-group-orderreshop-api/) — The OrderReshop API from TUI Group — 2 operation(s) for orderreshop.
- [TUI Group Order Retrieve API](https://apis.io/apis/tui-group/tui-group-orderretrieve-api/) — The OrderRetrieve API from TUI Group — 2 operation(s) for orderretrieve.
- [TUI Group Organization Group API](https://apis.io/apis/tui-group/tui-group-organizationgroup-api/) — The organizationGroup API from TUI Group — 1 operation(s) for organizationgroup.
- [TUI Group Organizations API](https://apis.io/apis/tui-group/tui-group-organizations-api/) — The organizations API from TUI Group — 2 operation(s) for organizations.
- [TUI Group Organizations2 API](https://apis.io/apis/tui-group/tui-group-organizations2-api/) — The organizations2 API from TUI Group — 35 operation(s) for organizations2.
- [TUI Group Ota API](https://apis.io/apis/tui-group/tui-group-ota-api/) — The Ota API from TUI Group — 12 operation(s) for ota.
- [TUI Group Packages API](https://apis.io/apis/tui-group/tui-group-packages-api/) — The Packages API from TUI Group — 1 operation(s) for packages.
- [TUI Group Partner Content Api (Beta) API](https://apis.io/apis/tui-group/tui-group-partner-content-api-beta-api/) — The Partner Content Api (Beta) API from TUI Group — 2 operation(s) for partner content api (beta).
- [TUI Group Passengers API](https://apis.io/apis/tui-group/tui-group-passengers-api/) — The passengers API from TUI Group — 1 operation(s) for passengers.
- [TUI Group Payments API](https://apis.io/apis/tui-group/tui-group-payments-api/) — The payments API from TUI Group — 1 operation(s) for payments.
- [TUI Group Persons API](https://apis.io/apis/tui-group/tui-group-persons-api/) — The persons API from TUI Group — 41 operation(s) for persons.
- [TUI Group Price calendar search API](https://apis.io/apis/tui-group/tui-group-price-calendar-search-api/) — The Price calendar search API from TUI Group — 1 operation(s) for price calendar search.
- [TUI Group Pricing API](https://apis.io/apis/tui-group/tui-group-pricing-api/) — The pricing API from TUI Group — 2 operation(s) for pricing.
- [TUI Group Printers API](https://apis.io/apis/tui-group/tui-group-printers-api/) — The printers API from TUI Group — 13 operation(s) for printers.
- [TUI Group Printers/reports API](https://apis.io/apis/tui-group/tui-group-printers-reports-api/) — The printers/reports API from TUI Group — 41 operation(s) for printers/reports.
- [TUI Group Promotions API](https://apis.io/apis/tui-group/tui-group-promotions-api/) — The promotions API from TUI Group — 3 operation(s) for promotions.
- [TUI Group Queues API](https://apis.io/apis/tui-group/tui-group-queues-api/) — The queues API from TUI Group — 9 operation(s) for queues.
- [TUI Group Redis API](https://apis.io/apis/tui-group/tui-group-redis-api/) — The redis API from TUI Group — 2 operation(s) for redis.
- [TUI Group Resources API](https://apis.io/apis/tui-group/tui-group-resources-api/) — The resources API from TUI Group — 159 operation(s) for resources.
- [TUI Group Route Feed API](https://apis.io/apis/tui-group/tui-group-route-feed-api/) — The Route Feed API from TUI Group — 1 operation(s) for route feed.
- [TUI Group Scanners API](https://apis.io/apis/tui-group/tui-group-scanners-api/) — The scanners API from TUI Group — 1 operation(s) for scanners.
- [TUI Group Search API](https://apis.io/apis/tui-group/tui-group-search-api/) — The Search API from TUI Group — 1 operation(s) for search.
- [TUI Group Seat Availability API](https://apis.io/apis/tui-group/tui-group-seatavailability-api/) — The SeatAvailability API from TUI Group — 4 operation(s) for seatavailability.
- [TUI Group Seats API](https://apis.io/apis/tui-group/tui-group-seats-api/) — The seats API from TUI Group — 3 operation(s) for seats.
- [TUI Group Segments API](https://apis.io/apis/tui-group/tui-group-segments-api/) — The segments API from TUI Group — 1 operation(s) for segments.
- [TUI Group Service List API](https://apis.io/apis/tui-group/tui-group-servicelist-api/) — The ServiceList API from TUI Group — 4 operation(s) for servicelist.
- [TUI Group Soap API](https://apis.io/apis/tui-group/tui-group-soap-api/) — The Soap API from TUI Group — 1 operation(s) for soap.
- [TUI Group Ssrs API](https://apis.io/apis/tui-group/tui-group-ssrs-api/) — The ssrs API from TUI Group — 1 operation(s) for ssrs.
- [TUI Group Supply API](https://apis.io/apis/tui-group/tui-group-supply-api/) — The Supply API from TUI Group — 1 operation(s) for supply.
- [TUI Group Timestamp API](https://apis.io/apis/tui-group/tui-group-timestamp-api/) — The timestamp API from TUI Group — 2 operation(s) for timestamp.
- [TUI Group Travel Message API](https://apis.io/apis/tui-group/tui-group-travelmessage-api/) — The TravelMessage API from TUI Group — 10 operation(s) for travelmessage.
- [TUI Group Trip API](https://apis.io/apis/tui-group/tui-group-trip-api/) — The trip API from TUI Group — 38 operation(s) for trip.
- [TUI Group Unique offer USL API](https://apis.io/apis/tui-group/tui-group-unique-offer-usl-api-api/) — The Unique offer USL API API from TUI Group — 1 operation(s) for unique offer usl api.
- [TUI Group User API](https://apis.io/apis/tui-group/tui-group-user-api/) — The user API from TUI Group — 11 operation(s) for user.
- [TUI Group Users API](https://apis.io/apis/tui-group/tui-group-users-api/) — The users API from TUI Group — 42 operation(s) for users.
- [TUI Group Utilities API](https://apis.io/apis/tui-group/tui-group-utilities-api/) — The utilities API from TUI Group — 1 operation(s) for utilities.
- [TUI Group Verified Travel Documents API](https://apis.io/apis/tui-group/tui-group-verifiedtraveldocuments-api/) — The verifiedTravelDocuments API from TUI Group — 3 operation(s) for verifiedtraveldocuments.
- [TUI Group Voucher Issuance API](https://apis.io/apis/tui-group/tui-group-voucherissuance-api/) — The voucherIssuance API from TUI Group — 3 operation(s) for voucherissuance.
- [TUI Group Vouchers API](https://apis.io/apis/tui-group/tui-group-vouchers-api/) — The vouchers API from TUI Group — 11 operation(s) for vouchers.
- [TUI Group Watch List API](https://apis.io/apis/tui-group/tui-group-watchlist-api/) — The watchList API from TUI Group — 4 operation(s) for watchlist.
- [TUI Group Air Shopping API](https://apis.io/apis/tui-group/tui-group-air-shopping-api/) — The Air Shopping API from TUI Group, for air shopping.
- [TUI Group Baggage API](https://apis.io/apis/tui-group/tui-group-baggage-api/) — The baggage API from TUI Group, for baggage.
- [TUI Group Booking/payments API](https://apis.io/apis/tui-group/tui-group-booking-payments-api/) — The booking/payments API from TUI Group, for booking/payments.
- [TUI Group Bookings API](https://apis.io/apis/tui-group/tui-group-bookings-api/) — The Bookings API from TUI Group, for bookings.
- [TUI Group Check In API](https://apis.io/apis/tui-group/tui-group-check-in-api/) — The Check In API from TUI Group, for check in.
- [TUI Group E Tickets API](https://apis.io/apis/tui-group/tui-group-e-tickets-api/) — The E Tickets API from TUI Group, for e tickets.
- [TUI Group Fare Rules API](https://apis.io/apis/tui-group/tui-group-fare-rules-api/) — The Fare Rules API from TUI Group, for fare rules.
- [TUI Group Graph API](https://apis.io/apis/tui-group/tui-group-graph-api/) — The Graph API from TUI Group, for graph.
- [TUI Group Graph QL API](https://apis.io/apis/tui-group/tui-group-graph-ql-api/) — The Graph QL API from TUI Group, for graph ql.
- [TUI Group Health API](https://apis.io/apis/tui-group/tui-group-health-api/) — The Health API from TUI Group, for health.
- [TUI Group Live Search Packages (Beta) API](https://apis.io/apis/tui-group/tui-group-live-search-packages-beta-api/) — The Live Search Packages (Beta) API from TUI Group, for live search packages (beta).
- [TUI Group Order Change API](https://apis.io/apis/tui-group/tui-group-order-change-api/) — The Order Change API from TUI Group, for order change.
- [TUI Group Organization Groups API](https://apis.io/apis/tui-group/tui-group-organization-groups-api/) — The Organization Groups API from TUI Group, for organization groups.
- [TUI Group Seat Maps API](https://apis.io/apis/tui-group/tui-group-seat-maps-api/) — The Seat Maps API from TUI Group, for seat maps.
- [TUI Group Settings API](https://apis.io/apis/tui-group/tui-group-settings-api/) — The Settings API from TUI Group, for settings.
- [TUI Group Token API](https://apis.io/apis/tui-group/tui-group-token-api/) — The Token API from TUI Group, for token.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Tui Group Webhooks](https://apis.io/asyncapis/tui-group/tui-group-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [tui-group](https://apis.io/servers/tui-group/tui-group/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [TUI Group Agentic Access](https://apis.io/agentic-access/tui-group/tui-group-agentic-access/)

#### JSON Schema (174)

The data models the API reads and writes.

- [AccommodationResponseModel](https://apis.io/schemas/tui-group/tui-group-accommodation-response-model/)
- [AccountExpirationUpdateRequest](https://apis.io/schemas/tui-group/tui-group-account-expiration-update-request/)
- [AccountForgotPasswordRequest](https://apis.io/schemas/tui-group/tui-group-account-forgot-password-request/)
- [AccountPasswordChallengeRequest](https://apis.io/schemas/tui-group/tui-group-account-password-challenge-request/)
- [AccountPasswordChallengeResetRequest](https://apis.io/schemas/tui-group/tui-group-account-password-challenge-reset-request/)
- [AccountPasswordChallengeVerifyRequest](https://apis.io/schemas/tui-group/tui-group-account-password-challenge-verify-request/)
- [AdHocMoveJourneyRequest](https://apis.io/schemas/tui-group/tui-group-ad-hoc-move-journey-request/)
- [AddBaggageRequest](https://apis.io/schemas/tui-group/tui-group-add-baggage-request/)
- [AddNewsRequest](https://apis.io/schemas/tui-group/tui-group-add-news-request/)
- [ApiFlightsOnly](https://apis.io/schemas/tui-group/tui-group-api-flights-only/)
- [ApiPackages](https://apis.io/schemas/tui-group/tui-group-api-packages/)
- [ApisQueueRequest](https://apis.io/schemas/tui-group/tui-group-apis-queue-request/)
- [ApplyOrganizationCreditRequest](https://apis.io/schemas/tui-group/tui-group-apply-organization-credit-request/)
- [AssignTailNumberRequest](https://apis.io/schemas/tui-group/tui-group-assign-tail-number-request/)
- [AutoAssignRequest](https://apis.io/schemas/tui-group/tui-group-auto-assign-request/)
- [AutoAssignRequestv2](https://apis.io/schemas/tui-group/tui-group-auto-assign-requestv2/)
- [AutoAssignSeatFeeQuoteRequest](https://apis.io/schemas/tui-group/tui-group-auto-assign-seat-fee-quote-request/)
- [AvailabilityRequestv3](https://apis.io/schemas/tui-group/tui-group-availability-requestv3/)
- [AvailabilitySimpleRequestv2](https://apis.io/schemas/tui-group/tui-group-availability-simple-requestv2/)
- [AvailabilityWithSsrRequest](https://apis.io/schemas/tui-group/tui-group-availability-with-ssr-request/)
- [AvailabilityWrapper](https://apis.io/schemas/tui-group/tui-group-availability-wrapper/)
- [BagTagPrintHistoryRequest](https://apis.io/schemas/tui-group/tui-group-bag-tag-print-history-request/)
- [BaggageAddRequestV3](https://apis.io/schemas/tui-group/tui-group-baggage-add-request-v3/)
- [BoardPassengerBaseRequest](https://apis.io/schemas/tui-group/tui-group-board-passenger-base-request/)
- [BoardingPassFilterRequest](https://apis.io/schemas/tui-group/tui-group-boarding-pass-filter-request/)
- …and 149 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Tui Group Context](https://apis.io/jsonld/tui-group/tui-group-context/)

#### Collections (20)

Postman and Open Collection request collections.

- [TravelMessage.v31](https://apis.io/collections/tui-group/open-tui-group-tui-b2bota-g7-travelmessage/)
- [CheckInHandler Service API](https://apis.io/collections/tui-group/open-tui-group-tui-checkinhandler-service-api/)
- [TUI Cruise Booking APIs](https://apis.io/collections/tui-group/open-tui-group-tui-cruise-booking-apis/)
- [Cruise Cabin Availability](https://apis.io/collections/tui-group/open-tui-group-tui-cruise-cabin-availability/)
- [TUI Cruise Price and Availability.](https://apis.io/collections/tui-group/open-tui-group-tui-cruise-price-and-availability/)
- [NSKCC Availability Search API](https://apis.io/collections/tui-group/open-tui-group-tui-flight-availability-search-api/)
- [flight-ndc-gateway-navitaire](https://apis.io/collections/tui-group/open-tui-group-tui-flight-ndc-gateway/)
- [HolidayOffersController API](https://apis.io/collections/tui-group/open-tui-group-tui-holiday-offers-controller-api/)
- [Meta Partner Package Live Search](https://apis.io/collections/tui-group/open-tui-group-tui-meta-partner-package-live-search/)
- [Meta Partner Packages & Flights](https://apis.io/collections/tui-group/open-tui-group-tui-meta-partner-packages-flights/)
- [Meta-Search-Generic API](https://apis.io/collections/tui-group/open-tui-group-tui-meta-search-generic-api/)
- [NewSkies-Digital-Api](https://apis.io/collections/tui-group/open-tui-group-tui-newskies-digital-api/)
- [NewSkies-GoNow-Api](https://apis.io/collections/tui-group/open-tui-group-tui-newskies-gonow-api/)
- [NewSkies Payment API](https://apis.io/collections/tui-group/open-tui-group-tui-newskies-payment-api/)
- [TUI NewSkies PriceFile Api](https://apis.io/collections/tui-group/open-tui-group-tui-newskies-pricefile-api/)
- [OTA Content API](https://apis.io/collections/tui-group/open-tui-group-tui-ota-content-api/)
- [Partner Content API](https://apis.io/collections/tui-group/open-tui-group-tui-partner-content-api/)
- [WallDy API](https://apis.io/collections/tui-group/open-tui-group-tui-search-walldy-api/)
- [Ship Content API](https://apis.io/collections/tui-group/open-tui-group-tui-ship-content-api/)
- [Supply](https://apis.io/collections/tui-group/open-tui-group-tui-supply/)

#### Overlays (132)

OpenAPI overlays, including conversational phrasing for each operation.

- [TUI Group Account Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-account-api-phrasing-overlay/)
- [TUI Group Air Shopping Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-air-shopping-api-phrasing-overlay/)
- [TUI Group Airlineprofile Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-airlineprofile-api-phrasing-overlay/)
- [TUI Group Apismessage Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-apismessage-api-phrasing-overlay/)
- [TUI Group Apo Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-apo-api-phrasing-overlay/)
- [TUI Group Auth Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-auth-api-phrasing-overlay/)
- [TUI Group Availability Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-availability-api-phrasing-overlay/)
- [TUI Group Baggage Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-baggage-api-phrasing-overlay/)
- [TUI Group Bagtag Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-bagtag-api-phrasing-overlay/)
- [TUI Group Boarding Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-boarding-api-phrasing-overlay/)
- [TUI Group Boardingdevices Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-boardingdevices-api-phrasing-overlay/)
- [TUI Group Booking Addons Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-addons-api-phrasing-overlay/)
- [TUI Group Booking Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-api-phrasing-overlay/)
- [TUI Group Booking Boardingpasses Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-boardingpasses-api-phrasing-overlay/)
- [TUI Group Booking Checkin Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-checkin-api-phrasing-overlay/)
- [TUI Group Booking Contacts Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-contacts-api-phrasing-overlay/)
- [TUI Group Booking History Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-history-api-phrasing-overlay/)
- [TUI Group Booking Journeys Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-journeys-api-phrasing-overlay/)
- [TUI Group Booking Passengers Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-passengers-api-phrasing-overlay/)
- [TUI Group Booking Payments Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-payments-api-phrasing-overlay/)
- [TUI Group Booking Retrieve Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-retrieve-api-phrasing-overlay/)
- [TUI Group Booking Seatmaps Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-seatmaps-api-phrasing-overlay/)
- [TUI Group Booking Seats Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-seats-api-phrasing-overlay/)
- [TUI Group Booking Segments Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-segments-api-phrasing-overlay/)
- [TUI Group Booking Ssrs Api Phrasing Overlay](https://apis.io/overlays/tui-group/tui-group-booking-ssrs-api-phrasing-overlay/)
- …and 107 more published on APIs.io

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [TUI Group API Rules](https://apis.io/rules/tui-group/tui-group-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [TUI Group Authentication](https://apis.io/security/tui-group/tui-group-authentication/)
- [TUI Group Domain Security](https://apis.io/security/tui-group/tui-group-domain-security/)
- [TUI Group Vulnerability Disclosure](https://apis.io/security/tui-group/tui-group-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [TUI Group Scopes](https://apis.io/scopes/tui-group/tui-group-scopes/)

#### Rate limits (1)

Published request limits.

- [TUI Group Rate Limits](https://apis.io/rate-limits/tui-group/tui-group-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.tuigroup.com/en)
- [Documentation](https://developer.tui/docs/overview)
- [Getting started](https://developer.tui/docs/getting-started)
- [API reference](https://developer.tui/api-catalog)
- [Sign up](https://signup.developer.tui)
- [Support](https://developer.tui/support)
- [Blog](https://www.tuigroup.com/en/Newsroom)
- [Security](https://vdp.tui.com/p/Policy)
- [Terms of service](https://developer.tui/terms-of-use)
- [Privacy policy](https://developer.tui/privacy-policy)
- [GitHub](https://github.com/tuigroup)

## API Evangelist rating

**Kin Score 57.0** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 85.7 |
| Contract quality | 54.2 |
| Contract governance | 31.8 |
| Operational transparency | 57.1 |
| Developer ergonomics | 70.8 |
| Access clarity | 26.6 |

**Agent readiness 38.8** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | verified |
| MCP Server | — |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | — |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 40.2** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/tui-group/](https://apis.io/providers/tui-group/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for TUI Group: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/tui-group/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
