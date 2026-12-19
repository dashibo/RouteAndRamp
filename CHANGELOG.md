# Changelog

All notable changes to Route & Ramp.

## [Unreleased]

First beta: 0.1.0-beta.1, see [Releases](../../releases).

### Added
- Briefing, weather: slope of the planned runway (uphill or downhill), from the runway analysis of the OFP or from the sim, and the elevation of the airport.
- Briefing, weather: the wind as an FMC or an Airbus MCDU takes it, in brackets below the METAR wind: magnetic, three digits. VRB is entered as a tailwind on the planned runway.
- Settings: QNH in hPa or inHg. The other unit stands below.
- Ferry fuel in yellow: the part of the route flown on it on the map, in the profile and in the flight log, and its share of the fuel on board.
- A ferry plan that is accepted but not loaded yet: shown as a dashed yellow line. The fuel check stays "FUEL SHORT" until the tanks are loaded.
- The words "FERRY FUEL" at the yellow part of the route, on the map and in the profile.
- A ferry flight carries no passengers: with ferry tanks on board, or a ferry plan accepted for this OFP, the passengers and their baggage are taken out of payload, zero fuel, take-off and landing weight, and the app says so. Cargo stays. The text of the OFP is not changed.
- Passengers stay on a ferry flight when the ferry system allows them with its tanks on board. The weights are then those of the sim, and the app says when somebody is missing there. Above the maximum take-off weight is then not covered by a special permit.

### Fixed
- Special permit up to 110 % of the maximum take-off weight: no longer shown while passengers are still on board in the sim, or when the ferry tanks are not live.
- Ferry tanks that are still being loaded or filled no longer count, as in the ferry system.
- Every device now shows the same fuel check in flight: BusTie-Link keeps what was on board at the departure, so a tablet opened only in the air no longer says FUEL SHORT while the phone says FUEL OK.
- The fuel at the departure is no longer kept for days: a moment from another day is forgotten. A landing back at the departure (round trip) no longer replaces it.
- Across the date line (180°) the "tanks empty" and transfer marks stay on the route.
- Visibility "M1/4SM" (less than a quarter mile) was read as 4 SM.
- When BusTie-Link stops answering, the aircraft mark and the sim values are no longer shown as live.
- The transfer hint names the real pump of the aircraft instead of 30 gal/h.
- Ferry transfer: the latest start now allows for the transfer pump of the aircraft (as the ferry system tells it, else 30 gal/h). It used to be the moment the wing tanks are empty, too late when the engines burn more than that. Ferry fuel that cannot arrive in time no longer counts.
- Headwind and crosswind now use the true direction of the runway. Where the magnetic variation is large, as in Greenland, they were off.
