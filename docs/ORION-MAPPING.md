# ORION Mapping

How the thinking behind UPS ORION maps into GeoCore, piece by piece.

ORION is not copied. Its method is translated into the system Paul Iyogun already owns. GeoCore decides what is true and where: where a place is, how far it is, and what it really costs to move. GeoAware OS decides how products feel and behave, and its side of this mapping is summarized here and lives in the GeoAware-OS repository: https://github.com/Omoluabi1003/GeoAware-OS

Founded by Paul Iyogun
Founder and Chief Architect
ETL GIS Consulting LLC

## The mapping

| ORION at UPS | In GeoCore |
|---|---|
| Map the entire network before routing anyone | Network layer as data: roads, one-ways, turn restrictions, bounds, and admin areas. Built from Natural Earth, OpenStreetMap, and Lenga GeoPackages, versioned, with source and licence per record. Replaces hand-typed geography. |
| A very large set of address points | Gazetteer and resolver: every place carries coordinates, precision (station, city, country, or unknown), confidence, source, and warnings. Country centroids and bounds for all country codes. See the Spatial Truth Standard. |
| Know every stop before the vehicle leaves | Stop set: pickup, drop-off, time window, size and weight, access notes, and known hazards. A route is priced on the whole set, never stop by stop. |
| Cost function, not shortest distance | route-cost operation, defined in the Routing and True Cost Standard: true cost = time + distance + idle + penalties + unknowns. Every answer returns the breakdown, not just a total. |
| Left turn penalty, penalize do not ban | Turn penalty table in the Routing and True Cost Standard, starting with ETL planning weights: left across traffic 50, loaded U-turn 45, tight entry 35, congested corridor 25, zigzag 20, right in and out 0. Low clearance and weight risk are a block, not points. |
| Zigzag penalty | Crossing back over the route costs points unless the total math wins, and the reason is logged. |
| Fast, good, not perfect | GeoCore answers keep hard deadlines. A good answer on time beats a perfect answer late. A timeout returns a degraded answer, labelled degraded, never a silent guess. |
| Dynamic re-pricing during the day | Live conditions layer: traffic, closures, weather, and time of day. Every live input carries a timestamp. Stale live data lowers confidence automatically. |
| The driver can leave the route | Override is data. The driver or user may override, the reason is logged, and logged reasons feed the next calibration of the weights. Override is never punished and never hidden. This matches Constitution Article IV: automated systems surface risk, humans keep judgment. |
| Measure everything: miles, fuel, idle minutes, cost | Scorecard fields in the Routing and True Cost Standard: miles, idle minutes, left turns per route, penalties applied, override count and reasons, on-time rate. No saving is claimed without these fields filled from real jobs. |
| Small waste at scale is big cost | Small waste rule: GeoCore tracks the small repeated wastes first, such as idle time, re-entry, and waiting on access, because at scale the small number is the big number. |

## The GeoAware OS side, in summary

- Map before move becomes a product rule.
- Screens show the cost breakdown, never bare miles, and route lines do not zigzag without a visible reason.
- AI may propose a route. GeoCore prices it. The human decides. AI must never invent a road, a turn, or a saving.
- Savings claims cite the scorecard, or are labelled planning estimates.

The full OS changes are proposed in the GeoAware-OS repository: https://github.com/Omoluabi1003/GeoAware-OS

## The flow after mapping

A product asks to move. GeoCore maps the whole place and prices every option the true cost way. The product presents one clear route with its breakdown. The human decides. Overrides and outcomes are logged. GeoCore calibrates.

## First product use

Haulveya bid scoring, the Jacksonville pilot, WaveAtlas distance and belongs-to answers, and ETL GIS Consulting LLC client audits.
