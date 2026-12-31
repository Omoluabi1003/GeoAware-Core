# Routing and True Cost Standard

GeoCore prices movement by its true cost, not by its distance.

This standard brings the thinking behind UPS ORION into GeoCore. ORION mapped the whole network first, then priced every route option with a cost function. GeoCore does the same for GeoAware products.

Founded by Paul Iyogun
Founder and Chief Architect
ETL GIS Consulting LLC

## Purpose

A short route can be a slow, risky, expensive route. A longer route can be faster, safer, and cheaper in total. Products that price movement by miles alone will pick the wrong route and call it efficient.

This standard defines how GeoCore prices a route, what every route answer must contain, and how the prices are calibrated from real work.

## Rules

1. Map before move. No route, ranking, or proximity answer comes from partial geography. The network, the stops, and the constraints are mapped first.
2. Price the whole stop set. A route is priced on every stop together: pickup, drop-off, time windows, size, weight, access notes, and known hazards. Never stop by stop in isolation.
3. True cost is a sum, not a distance. True cost = travel time + distance cost + idle time + turn penalties + zigzag penalty + unknown access penalty.
4. Penalize, do not ban. A penalized move is allowed when the total math still wins. The reason is logged.
5. Safety and law are blocks, not penalties. Low clearance, weight limits, legal restrictions, and operating gates stop a route outright. No score can buy past a block. For Haulveya, registration under Florida Chapter 507 is an operating gate, not a penalty.
6. Every answer shows its work. A route answer returns the total, the breakdown by component, the penalties applied, the blocks avoided, precision, confidence, source, the timestamp of any live inputs, and a plain list of what was not known.
7. Degraded, never silent. A timeout or a stale live input returns a degraded answer, labelled degraded, with confidence lowered. GeoCore never fills a gap with a silent guess.
8. Overrides are data. A driver or user may override a route. The override and its reason are logged, never punished and never hidden, and the logged reasons feed the next calibration of the penalty weights.
9. No saving is claimed without evidence. A saving claim needs scorecard fields filled from real jobs: miles, idle minutes, left turns per route, penalties applied, override count and reasons, and on-time rate. Anything else is a planning estimate and must be labelled as one.

## Penalty weights

These are ETL starting values for planning. They are not measured results. They are calibrated from timed jobs, starting with Haulveya, and any change to them is recorded with its reason.

| Move | Weight |
|---|---|
| Left turn across oncoming traffic | 50 |
| U-turn with a load | 45 |
| Tight or difficult entry | 35 |
| Congested corridor | 25 |
| Zigzag, crossing back over the route | 20 |
| Right turn in and out | 0 |
| Low clearance or weight risk | Block, not points |
| Legal or registration gate not met | Block, not points |

## Live conditions

Traffic, closures, weather, and time of day can re-price a route during the day. Every live input carries a timestamp. When a live input is stale, confidence drops and the answer says so.

## Consumers

- Haulveya: bid scoring first, then route presentation and re-pricing before pickup.
- WaveAtlas: distance and belongs-to answers, through the spatial truth standard.
- ETL GIS Consulting LLC: client audits that find the small repeated wastes on a client's map before they become big costs.

## Related standards

- Spatial Truth Standard (SPATIAL-TRUTH.md): the operations that supply the geography this standard prices.
- Decision record: ADR-0008, Why GeoCore Prices Routes by True Cost.
