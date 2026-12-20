---
id: transit-and-distance-matrix
name: London & Brighton Transit & Distance Matrix
parent_id: london
location_type: Reference
atmosphere: 'The lifeblood of Tessa''s narratives: a meticulously mapped operational
  spine of London and Brighton, where every cab ride, Tube transfer, and Brighton
  escape is anchored to real-world distances, walking times, and transit networks.
  From the cobbled alleys of Marylebone to the seafront glow of Kemptown, this matrix
  ensures every story''s geography feels lived-in, precise, and unbroken across 80
  novellas.'
secrets_here: Zero continuity drift is enforced through hyper-specific anchoring—every
  destination, cab fare, Tube route, and Brighton train schedule aligns with real
  UK distances and transit times. The matrix guarantees that Tessa's movements from
  her W1 flat to Canary Wharf, ExCeL, or Kemptown are etched with the same realism
  as her walk to Soho or cycle to Bond Street, creating a seamless, immersive London/Brighton
  backdrop.
---

## London & Brighton Transit & Distance Matrix (Anti-Drift Reference)

All distances and travel times below are anchored to **Tessa's Home Base (Chiltern Street, Marylebone, W1)** so there is zero continuity drift across all 80 stories.

| Destination | Distance from W1 Flat | Walk | Cycle (Santander/Lime) | Uber / Black Cab (Day) | Uber / Black Cab (Late Night) | Tube / Elizabeth Line / Rail |
|---|---|---|---|---|---|---|
| `tessas-marylebone-flat` | 0.0 km (Home Base) | 0 min | 0 min | 0 min | 0 min | Baker St (6 min walk) / Bond St (8 min walk) |
| `oxford-street` | 0.6 km | 8 min walk | 3 min cycle | 5-8 min Uber/Cab | 3-4 min late-night | Walk south down Marylebone Lane |
| `mayfair` | 0.9 km | 11 min walk | 4 min cycle | 6-10 min Uber/Cab | 4-5 min late-night | Bond St -> Green Park (Jubilee, 2 min) |
| `regent-street` | 1.0 km | 12 min walk | 5 min cycle | 7-12 min Uber/Cab | 4-6 min late-night | Baker St -> Oxford Circus (Bakerloo, 3 min) |
| `soho` | 1.2 km | 15 min walk | 6 min cycle | 8-14 min Uber/Cab | 5-7 min late-night | Bond St -> Tottenham Ct Rd (Elizabeth/Central, 2 min) |
| `piccadilly` | 1.5 km | 18 min walk | 7 min cycle | 9-15 min Uber/Cab | 5-7 min late-night | Baker St -> Piccadilly Circus (Bakerloo, 6 min) |
| `theatreland` | 1.7 km | 21 min walk | 8 min cycle | 10-16 min Uber/Cab | 6-8 min late-night | Bond St -> Tottenham Ct Rd + 4 min walk |
| `west-end` | 1.2 km | 15 min walk | 6 min cycle | 8-14 min Uber/Cab | 5-7 min late-night | Bakerloo / Central / Jubilee / Elizabeth lines |
| `paddington-station` | 1.4 km | 17 min walk | 6 min cycle | 7-12 min Uber/Cab | 5-6 min late-night | Baker St -> Paddington (Bakerloo/H&C, 4 min) |
| `euston-station` | 1.6 km | 20 min walk | 7 min cycle | 8-14 min Uber/Cab | 5-7 min late-night | Great Portland St -> Euston Sq (2 min) |
| `kings-cross-station` | 2.4 km | 30 min walk | 10 min cycle | 12-18 min Uber/Cab | 7-9 min late-night | Baker St -> King's Cross St Pancras (H&C/Circle/Met, 6 min) |
| `waterloo-station` | 3.1 km | 38 min walk | 13 min cycle | 15-24 min Uber/Cab | 9-12 min late-night | Baker St -> Waterloo (Bakerloo, 10 min) or Jubilee from Bond St (6 min) |
| `olympia-london` | 5.8 km | N/A (72 min) | 22 min cycle | 22-32 min Uber/Cab | 14-18 min late-night | Bond St -> Shepherd's Bush (Central, 11 min) + Overground 1 stop |
| `westfield-london` | 5.6 km | N/A (70 min) | 21 min cycle | 20-30 min Uber/Cab | 13-17 min late-night | Bond St -> Shepherd's Bush (Central, 11 min) |
| `canary-wharf` | 10.2 km | N/A | 38 min cycle | 32-45 min Uber/Cab | 20-26 min late-night | Bond St -> Canary Wharf (Elizabeth line, 13 min; Jubilee, 19 min) |
| `greenwich` | 11.5 km | N/A | 42 min cycle | 35-50 min Uber/Cab | 22-28 min late-night | Bond St -> North Greenwich (Jubilee, 22 min) |
| `the-o2` | 11.8 km | N/A | 44 min cycle | 35-50 min Uber/Cab | 22-28 min late-night | Bond St -> North Greenwich (Jubilee, 22 min) |
| `westfield-stratford` | 11.2 km | N/A | 40 min cycle | 35-48 min Uber/Cab | 22-28 min late-night | Bond St -> Stratford (Elizabeth line, 16 min; Central, 22 min) |
| `excel-london` | 14.5 km | N/A | 52 min cycle | 38-55 min Uber/Cab | 24-30 min late-night | Bond St -> Custom House (Elizabeth line, 20 min) |
| `london-city-airport` | 16.0 km | N/A | N/A | 40-58 min Uber/Cab | 25-32 min late-night | Bond St -> Canning Town (Jubilee) -> DLR to LCY (30 min total) |
| `heathrow-airport` | 27.0 km | N/A | N/A | 45-65 min Uber/Cab | 30-38 min late-night | Paddington Heathrow Express (15 min) or Bond St Elizabeth line (30 min) |
| `brighton` | 86.0 km (53 mi) | N/A | N/A | 95-130 min car | 85-100 min car | Victoria -> Brighton (55-60 min fast train) or London Bridge -> Brighton (62 min) |
| `kemptown-brighton` | 87.5 km | N/A (18 min from Brighton Stn) | 6 min from Brighton Stn | 6-9 min cab from Brighton Stn | 4-6 min cab | Train to Brighton Stn (55-60 min) + 18 min seafront walk / 6 min Uber |

## Key Inter-Hub Transfer Times (Used Between Venues)
- **Soho ↔ Mayfair:** 0.8 km · 10 min walk · 4 min cycle · 5 min cab.
- **Soho ↔ Theatreland (Shaftesbury Ave / Covent Garden):** 0.6 km · 7 min walk · 3 min cab.
- **Soho ↔ Piccadilly:** 0.7 km · 9 min walk · 4 min cab.
- **Soho ↔ Canary Wharf:** 9.5 km · 11 min on Elizabeth line (Tottenham Ct Rd → Canary Wharf) · 20–25 min late-night Uber.
- **Canary Wharf ↔ ExCeL London:** 4.5 km · 4 min on Elizabeth line (Custom House) or 10 min DLR · 10–12 min Uber.
- **Canary Wharf ↔ London City Airport (LCY):** 5.2 km · 12 min DLR (via Canning Town) · 12–15 min Uber.
- **Canary Wharf ↔ The O2 / Greenwich:** 2.5 km (across river) · 2 min Jubilee line (1 stop to North Greenwich) · 10 min Uber via Blackwall/Silvertown.
- **Olympia London ↔ Westfield London (White City):** 1.6 km · 19 min walk · 6 min cycle · 6–9 min Uber · 1 stop Overground.
- **Mayfair / Soho ↔ King's Cross / St Pancras:** 2.6 km · 10 min Victoria/Piccadilly line · 10–15 min Uber.
- **Brighton Station ↔ Kemptown (St James's St):** 1.4 km · 18 min walk · 6 min cycle · 6 min cab.