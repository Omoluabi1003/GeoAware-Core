# ADR-0008: Why GeoCore Prices Routes by True Cost

## Status
Proposed

## Context
UPS built ORION to price every route on its whole network. ORION did not ban left turns. It put a price on them, because a left turn across traffic means idling, delay, fuel, and risk. UPS figures for ORION are projections for the system as a whole, and they show the scale of the prize: small repeated wastes, priced honestly, become large savings.

GeoAware now has a product that lives or dies on this question. Haulveya matches hauls to drivers by route overlap, detour, and capacity. Scoring those bids by distance or price alone repeats the mistake ORION was built to fix: the shortest route is often not the cheapest route once idle time, hard turns, tight access, and unknown conditions are priced in.

GeoCore is already the spatial authority for the ecosystem. If true cost is not defined here, every product will invent its own version.

## Decision
GeoCore adopts true cost routing. Routes are mapped in full first, then priced as travel time plus distance cost plus idle time plus penalties plus unknowns, under the Routing and True Cost Standard. Penalized moves are allowed when the total math wins, with the reason logged. Safety and law are blocks, not penalties. Every route answer shows its breakdown, precision, confidence, and source.

## Consequences
- Haulveya bid scoring uses true cost, so the winning bid is the lowest true cost, not the lowest miles or the lowest sticker price.
- Penalty weights start as ETL planning values and are calibrated from timed jobs. They are never presented as measured results before that calibration exists.
- ETL GIS Consulting LLC can offer the same method as a client audit: map the whole operation, find the small repeated wastes, price them.
- Products must show cost breakdowns instead of bare miles, which adds design and review work under GeoAware OS.
- GeoCore takes on a data duty: the network and gazetteer must be real, versioned data, or true cost answers are not trustworthy.

## Review Triggers
- The first 20 timed Haulveya jobs are complete, and the penalty weights are reviewed against their override logs and on-time results.
- Any pattern of safety related overrides, where drivers repeatedly reject priced routes for safety reasons the model missed.
- A second product adopts route-cost, at which point the weights and the breakdown format are reviewed for shared use.
