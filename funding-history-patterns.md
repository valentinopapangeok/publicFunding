# Funding History Patterns

Generated: 2026-12-23 13:10

This report uses the accumulated Geo-K monitor history. Opening/deadline statistics are only computed when a source exposes those dates.

## Source Seasonality

| Source | Calls | Current | Date pairs | Median open window | Window range | Opening months | Deadline months | First-seen months | Typical pattern |
| --- | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- |
| ARPA | 2 | 0 | 0 |  |  |  |  | Sep (1), Oct (1) | rolling/no fixed deadline |
| ASI | 4 | 0 | 0 |  |  |  | Oct (2), Sep (1), Nov (1) | Sep (2), Oct (2) | needs more history |
| ECMWF Copernicus | 6 | 0 | 6 | 65d | 42-91d | Jul (3), Sep (2), Jun (1) | Sep (3), Nov (2), Oct (1) | Sep (6) | medium-window |
| ESA Business Applications | 3 | 2 | 0 |  |  | Dec (1), Mar (1) |  | Sep (3) | rolling/no fixed deadline |
| ESA GSTP | 69 | 4 | 0 |  |  |  | Nov (40), Oct (4), Dec (1), Jan (1) | Sep (31), Oct (21), Nov (16), Dec (1) | needs more history |
| ESA OSIP | 243 | 11 | 0 |  |  |  | Sep (29), Jan (25), Nov (19), Oct (12), Dec (7) | Sep (121), Oct (67), Nov (52), Dec (3) | needs more history |
| ESA-star | 74 | 38 | 50 | 52d | 14-1510d | Sep (14), Jul (10), Nov (9), Dec (8), Oct (4) | Oct (12), Sep (10), Nov (9), Dec (8), Jan (6) | Sep (37), Nov (20), Oct (11), Dec (6) | medium-window |
| EU Funding & Tenders | 43 | 16 | 43 | 153d | 60-231d | Apr (11), Oct (9), May (8), Nov (6), Feb (4) | Sep (19), Jan (7), Nov (5), Mar (5), Feb (4) | Sep (27), Oct (9), Nov (6), Dec (1) | long-window |
| Erasmus+ | 19 | 18 | 19 | 82d | 68-97d | Dec (16), Nov (3) | Mar (10), Feb (9) | Dec (16), Nov (3) | medium-window |
| LIFE/CINEA | 9 | 1 | 9 | 154d | 154-317d | Apr (9) | Sep (8), Mar (1) | Sep (9) | long-window |
| Lazio Innova | 6 | 6 | 1 | 680d | 680-680d | Nov (2) | Oct (1) | Nov (6) | very long or rolling |
| Local innovation contests | 1 | 0 | 0 |  |  |  | Sep (1) | Sep (1) | needs more history |
| MIMIT / Invitalia | 2 | 2 | 0 |  |  | Oct (1) |  | Sep (2) | rolling/no fixed deadline |
| PID / Camere di Commercio | 13 | 5 | 0 |  |  |  |  | Sep (5), Oct (5), Nov (2), Dec (1) | rolling/no fixed deadline |

## Window Buckets

| Source | <=45d | 46-90d | 91-180d | >180d |
| --- | ---: | ---: | ---: | ---: |
| ARPA | 0 | 0 | 0 | 0 |
| ASI | 0 | 0 | 0 | 0 |
| ECMWF Copernicus | 2 | 3 | 1 | 0 |
| ESA Business Applications | 0 | 0 | 0 | 0 |
| ESA GSTP | 0 | 0 | 0 | 0 |
| ESA OSIP | 0 | 0 | 0 | 0 |
| ESA-star | 21 | 19 | 4 | 6 |
| EU Funding & Tenders | 0 | 2 | 29 | 12 |
| Erasmus+ | 0 | 18 | 1 | 0 |
| LIFE/CINEA | 0 | 0 | 8 | 1 |
| Lazio Innova | 0 | 0 | 0 | 1 |
| Local innovation contests | 0 | 0 | 0 | 0 |
| MIMIT / Invitalia | 0 | 0 | 0 | 0 |
| PID / Camere di Commercio | 0 | 0 | 0 | 0 |

## Reading The Pattern

- `Opening months` are the actual issue/opening dates when the source exposes them.
- `First-seen months` are when Geo-K's monitor first captured the call; this is useful for sources that do not expose a clean opening date.
- `Date pairs` indicates how much evidence supports the open-window statistics for that source.
- The history improves every day the monitor runs. For older years, we still need source-specific backfill, starting with EU Funding & Tenders and ESA Business Applications.
