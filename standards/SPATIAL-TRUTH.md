# Spatial Truth Standard

GeoCore is the authority for what is true and where.

Products, AI systems, and outside sources may observe a place or repeat a claim about a place. GeoCore decides what the geography actually supports, and every GeoCore answer carries the evidence for that decision.

Founded by Paul Iyogun
Founder and Chief Architect
ETL GIS Consulting LLC

## The answer contract

Every operation in this standard returns, where the operation supports it:

- precision: station, city, country, or unknown, or a stated distance or boundary result
- confidence: a number from 0 to 100
- source: where the geography came from, with licence where the record carries one
- warnings: a plain list of anything that weakens the answer, including ambiguity, stale inputs, and what was not known

An answer without precision, confidence, and source is not a GeoCore answer.

## Operations

### resolve-place

Resolves a named place to reference geography.

- Inputs: a place query, and an optional qualifier such as a country or region.
- Outputs: one resolved location with coordinates, kind (world, country, region, county, city, locality, landmark, or station), hierarchy label, bounding box where known, radius, aliases, precision, confidence, source, and warnings.
- Ambiguity: when more than one real place matches, the operation returns the candidates and asks for the intended geography. It does not guess. Paris in France and Paris in Texas are both correct answers to different questions.

### within

Answers whether a point falls inside a place or boundary.

- Inputs: a point (latitude and longitude) and a resolved place or boundary.
- Outputs: yes or no, the boundary used, its precision, confidence, source, and warnings.
- A point near a boundary edge is reported with lowered confidence and a warning, not a false certainty.

### distance-to

Answers the distance between two points or places.

- Inputs: two points, or two resolved places.
- Outputs: distance in kilometres, the points actually used, precision, confidence, source, and warnings.
- Distance between places uses their resolved reference points, and the answer says so. It never presents a centroid distance as a door to door distance.

### belongs-to

Answers which place a point, station, or record belongs to.

- Inputs: a point or a record with geography, and the level asked for (city, region, or country).
- Outputs: the belonging place at that level, precision, confidence, source, and warnings.
- Where the record's own geography conflicts with its stated country or region, the answer follows the geography, keeps the conflict in warnings, and never substitutes listener, device, or stream server location for the place itself.

### verify-place-claim

Tests a claim about a place against GeoCore reference geography.

- Inputs: a claim, made of any combination of coordinates, a named place, and a boundary, plus the claim's own source.
- Outputs: one of verified, degraded, or rejected, with precision, confidence, source, the distance from the reference geography where relevant, and warnings.
- Verified means the claim matches reference geography at the stated precision. Degraded means the claim is usable only as context, with the weakness named. Rejected means the geography does not support the claim.

## Honest phases

- Phase A, this standard: the operations are defined. resolve-place is the only operation the current GeoCore service in WaveAtlas performs.
- Until an operation is implemented and tested, products must label its result not-performed. No product copy may claim verification, within, distance, or belongs-to results that the code has not produced.
- Phase B: implement within, distance-to, and belongs-to on the gazetteer and boundary data, with the golden test places passing: Paris, Lagos, London, and Georgia in both meanings, plus Jacksonville, Abuja, Accra, and Kumasi.
- Phase C: implement verify-place-claim and the route-cost operation defined in the Routing and True Cost Standard.

## Data rule

Geography is data, not code. The gazetteer is built from open sources, including Natural Earth, OpenStreetMap, and the Lenga Maps GeoPackages, versioned as data, with source and licence per record. Hand curated entries are kept only as overrides for known hard cases, such as two real places with one name.
