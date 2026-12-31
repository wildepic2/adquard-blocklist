# adquard-blocklist

A curated Adblock Plus / AdGuard-style blocklist targeting conspiracy and
pseudoscience sites, right-wing and extremist media, party websites of
radical-right organizations, state propaganda outlets, documented fake-news /
clickbait sites, and documented hate or harassment platforms — with a focus on
DACH (Germany, Austria, Switzerland), Hungary, the US, the UK, and
international outlets.

The list lives in a single file: [`blocklist.txt`](blocklist.txt).

## Usage

Add the raw file URL to your ad blocker:

- **AdGuard Home** — *Filters → DNS blocklists → Add a custom list*
- **uBlock Origin / Adblock Plus** — *Filter lists → Custom → Import* the raw URL
- **AdGuard Browser Extension** — *Filters → Custom filters*

Raw URL:

```
https://raw.githubusercontent.com/wildepic2/adquard-blocklist/main/blocklist.txt
```

## Format

The file uses the [Adblock Plus filter syntax](https://adblockplus.org/filters)
(`[Adblock Plus 2.0]` header). All rules are domain rules of the form
`||example.com^`, which block the domain and its subdomains. Lines starting
with `!` are comments: metadata in the header, section headers
(`! ===== N. Title =====`), and sourcing notes for each subsection
(`! --- ... ---`).

## Sections

1. Conspiracy / pseudoscience sites (DACH)
2. German right-wing / right-populist media & tabloids
3. Right-wing media (Austria / Switzerland)
4. Austrian / Swiss tabloids
5. Hungarian right-wing / formerly government-aligned media
6. Websites of radical-right parties
7. US right-wing / right-populist media
8. US conspiracy / fringe sites & alt-video platforms
9. State disinformation / propaganda outlets (Russia, China, Iran, Belarus, North Korea, Syria, Cuba, Venezuela, Turkey, Gulf states, Vietnam, South Asia, Middle East / Africa, other Asia)
10. Documented fake-news / clickbait sites
11. US clickbait aggregators / tabloids
12. UK right-wing / tabloid media
13. Documented extremist / hate / harassment sites (international)
14. Anti-LGBTQ / anti-trans / gender-critical sites and organizations

Each section lists a base set of domains followed by an `Additions` subsection
with the evidence and sourcing for the added entries.

## Editorial notes

- Political categorization is not a claim that every article or user on a
  listed site is false, extremist, or harmful.
- Domain rules block entire sites, including subdomains; a few broad rules
  (e.g. `yahoo.com`, `msn.com`, `rumble.com`, `harrypotter.com`) have a large
  blast radius and are called out in the file header.
- State-media entries denote state ownership/control or documented state
  alignment, not automatic falsity of every report.
- Designations by external organizations (e.g. SPLC) are attributed to the
  cited source and are only claimed where explicitly marked.
- Evidence sources are indexed in the file header (Belltower.News, Correctiv,
  Psiram, Kontrast, DÖW, ISD, AP, PolitiFact, Snopes, Full Fact, MBFC, SPLC,
  and official outlet sites).

## Versioning

The `Version` and `Last updated` fields are maintained in the `blocklist.txt`
header. Bump the version on every substantive change to the rules.
