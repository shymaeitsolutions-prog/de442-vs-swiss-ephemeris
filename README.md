# NASA JPL DE442 vs Swiss Ephemeris: 870 planetary positions, 1900–2035

Shymea compared 870 planetary positions from NASA JPL's DE442 ephemeris with the Swiss Ephemeris, the engine most astrology software uses.

**Result:** the median difference is **0.17 arcseconds**. In all 870 comparisons, the two never disagreed about a zodiac sign or a whole degree.

Full write-up: https://www.shymea.com/research/ephemeris-accuracy/

## The file

`shymea-de442-vs-swiss-ephemeris-2026-09-06.csv` has 870 rows: 87 moments between 20 March 1900 and 7 November 2035, with ten bodies at each moment (Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn, Uranus, Neptune, Pluto).

| Column | Meaning |
|---|---|
| `utc_instant` | The moment, in UTC (ISO 8601) |
| `body` | Sun, Moon or planet |
| `shymea_de442_longitude_deg` | Longitude from NASA JPL DE442, in degrees (0–360, tropical zodiac) |
| `swiss_ephemeris_longitude_deg` | Longitude from the Swiss Ephemeris, in degrees |
| `difference_arcsec` | The gap between the two, in arcseconds |

Longitudes are apparent geocentric ecliptic longitudes of date, the positions a Western astrology chart shows. Divide by 30 to get the sign: 0 = Aries, 1 = Taurus, and so on up to 11 = Pisces.

## Results by body

| Body | Median gap (″) | Largest gap (″) |
|---|---|---|
| Sun | 0.08 | 1.80 |
| Moon | 1.94 | 26.73 |
| Mercury | 0.15 | 3.28 |
| Venus | 0.16 | 2.09 |
| Mars | 0.16 | 1.40 |
| Jupiter | 0.15 | 0.69 |
| Saturn | 0.11 | 0.42 |
| Uranus | 0.09 | 0.34 |
| Neptune | 0.12 | 0.75 |
| Pluto | 0.27 | 0.77 |
| **All 870** | **0.17** | **26.73** |

The Moon moves fastest, so it shows the largest gaps. Its largest gaps fall in 1900–1905; from 1950 on, the Moon never differs by more than 7.6″. Even the largest gap is less than 1/130 of a degree.

## What this does and does not show

- It shows that a chart computed from DE442 and a chart computed from the Swiss Ephemeris put every body in the same sign and degree for every moment tested.
- It does not cover house cusps, which depend on the house system and the birth place.
- It compares two ephemerides with each other. It does not say which one is closer to the true sky, and it says nothing about whether astrology works.

## Licence and credit

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt the data, including for commercial use. **Credit is required.** Please use:

> Data: Shymea, DE442 vs Swiss Ephemeris comparison, https://www.shymea.com/research/ephemeris-accuracy/ (CC BY 4.0)

## About Shymea

[Shymea](https://www.shymea.com/) is a Western astrology app that computes every chart from NASA JPL's DE442.
