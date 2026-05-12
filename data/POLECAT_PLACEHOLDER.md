# POLECAT data (not redistributed)

The comparison scripts in this release compare GENOME against POLECAT. POLECAT is **not** redistributed in this repository — you must download it directly from Harvard Dataverse.

## Source

> Scarborough, Grace I.; Bagozzi, Benjamin E.; Beger, Andreas; Berrie, John;
> Halterman, Andrew; Schrodt, Philip A.; Spivey, Jevon, 2023, *POLECAT Weekly Data*,
> <https://doi.org/10.7910/DVN/AJGVIT>, Harvard Dataverse, V62.

File to download: **`ngecEvents.DV.2024.txt`** (the 2024 annual extract).

## Where to place it

Save the downloaded file as:

```
data/POLECAT.csv
```

(same directory as this file).

The scripts auto-detect either of two layouts:

1. **Raw Dataverse extract** — `ngecEvents.DV.2024.txt` (tab-separated, snake_case columns). Just rename it to `POLECAT.csv` and the scripts will parse it as TSV.
2. **Pre-converted CSV** — a comma-separated file with title-case columns (`Event ID, Event Date, Event Type, Actor Country, Recipient Country, ...`), as exported by some POLECAT mirrors.

## Required columns

The scripts only read the following columns. If your copy uses different names, rename them:

| Logical name | Dataverse (snake_case) | Mirror (title-case) |
|---|---|---|
| Event date | `date` or `event_date` | `Event Date` |
| Event type | `event_type` | `Event Type` |
| Actor country | `actor_country` | `Actor Country` |
| Recipient country | `recipient_country` | `Recipient Country` |

## Coverage window

The paper compares POLECAT to GENOME over **2024-02-01 – 2024-06-29** (150 days). The annual 2024 extract covers this window plus the rest of 2024. The scripts filter to the comparison window automatically.

## License note

POLECAT is distributed under its own terms (see the Dataverse landing page linked above). It is **not** covered by this repository's licence.
