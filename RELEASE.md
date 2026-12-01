# v0.2.0 - Verified quote file and relationship map

> **Depends On:** INDEX.md
> **Token Estimate:** ~263 tokens

**2026-11-23**

## What's Changed

- New `voice/crow-voice-quotes.md` with 22 verified canon lines grouped under
  Combat, Grief (Amanda), Partnership (Guardian), Mara Sov, Guilt (Uldren's
  legacy), Determination, Partnership (Glint), Threat (Fikrul) and Humor.
- `world/relationships-map.md` grew from 5 edges to 14, adding Petra Venj,
  Eido, Eramis, Amanda Holliday, Osiris, Zavala, Ikora Rey, Mithrax and
  Cayde-6 with the feeling attached to each.
- `world/locations.md` adds The Farm, The EDZ, The Leviathan, The Black Garden
  and The House of Light, each with why Crow goes there.
- `world/factions.md` adds the Cabal, the Vex and the Guardian entries.
- README and TOOLS.md move the query interface count from 98 to 101 checks.
- New `header.png` banner for the README.

## Verification

`bash tests/master-audit.sh` 22/22 suites, 0 unverified quotes, 68 database
checks, 101 query interface checks, 13/13 MCP contract checks.
