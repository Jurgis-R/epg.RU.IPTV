# Russian IPTV EPG

This repository builds a playlist-matched XMLTV guide for:

https://iptv-org.github.io/iptv/languages/rus.m3u

## TV-box EPG URL

Use this URL in the TV box after the first successful GitHub Actions build:

`https://raw.githubusercontent.com/Jurgis-R/epg.RU.IPTV/data/epg.xml.gz`

Uncompressed alternative:

`https://raw.githubusercontent.com/Jurgis-R/epg.RU.IPTV/data/epg.xml`

The `data` branch is generated automatically. The guide is rebuilt every 12 hours and can also be started manually from the repository's Actions tab.

## How the guide is built

- Uses the official [iptv-org/epg grabber](https://github.com/iptv-org/epg).
- Uses [channels.xml](./channels.xml) as the custom channel map. Its `site_id` values identify channels at the upstream EPG sources; its `xmltv_id` values are the exact IDs used by the target M3U.
- Collects programme schedules from the mapped sources, then emits XMLTV channel and programme records under the playlist IDs.
- Validates the generated guide against the current playlist before publishing. A build with too few matching channels or programme records is rejected.
- Publishes both plain XML and gzip XMLTV to the `data` branch.

The guide is not a static channel list: it contains actual `<channel>` and `<programme>` records. The source coverage depends on the upstream providers and their current availability.

## Exact channel-ID cross-check

The playlist snapshot checked on 2026-12-07 had 698 entries and 698 unique `tvg-id` values. These were compared against eleven upstream channel catalogues:

| Source catalogue | Exact playlist IDs mapped |
|---|---:|
| 9tv.co.il | 1 |
| cgates.lt | 4 |
| ctc.ru | 1 |
| epg.iptvx.one | 227 |
| galamtv.kz | 11 |
| horizon.tv | 1 |
| magticom.ge | 3 |
| programetv.ro | 1 |
| teliatv.ee | 14 |
| tv.blue.ch | 1 |
| tv.mail.ru | 226 |
| **Unique IDs across all eleven** | **334 / 698** |

The combined map adds **107 IDs** beyond the original IptvX-only map. **364 IDs** currently have no exact match in these eleven catalogues. Counts above are exact playlist-ID matches; successful programme retrieval is verified separately by the build and published guide.

## Additional upstream candidates checked (2026-12-07)

No new mapping was accepted from this pass:

| Candidate | Finding |
|---|---|
| [FreeEPG Russia](https://www.free-epg.de/countries/ru) | Active Russian XMLTV feed; catalogue IDs use forms such as `2x2.ru`, not the playlist's exact `2x2.ru@SD`. No automatic mapping. |
| [EPG.today](https://epg.today/free) | Weekly Russia/CIS feed covers 2026-12-06 to 2026-12-12; the compressed XMLTV could not be inspected for exact IDs in this run. |
| [tv.dir.bg](https://github.com/iptv-org/epg/tree/master/sites/tv.dir.bg) | Active scraper; its two exact playlist IDs are already covered by other sources. Public TV1000 schedule page still displayed 2026-10-26. |
| [tv.post.lu](https://github.com/iptv-org/epg/tree/master/sites/tv.post.lu) | Russian-language `vijuTV1000russkoe.ru@SD` is already mapped by existing sources; live API programme response was not independently verified. |
| [tv.blue.ch](https://github.com/iptv-org/epg/tree/master/sites/tv.blue.ch) | Exact Russian-channel IDs found are already covered elsewhere; no additional unique playlist IDs. |
| [go3.ee](https://github.com/iptv-org/epg/tree/master/sites/go3.ee) | Active scraper, but its channel catalogue has empty `xmltv_id` values. |
| [vantagetv.ee](https://github.com/iptv-org/epg/tree/master/sites/vantagetv.ee) | Four active catalogue entries; none matches the current Russian playlist. |
| [Runigma](https://runigma.com.ua/EPG/1w.php) | Satellite/IPTV source configuration found, but the latest published satellite EPG timestamp shown was 2026-10-27; stale for this run. |

## Repository files

- [channels.xml](./channels.xml) — upstream source/site IDs mapped to playlist `tvg-id` values.
- [coverage.csv](./coverage.csv) — playlist entries and source catalogues with exact matches.
- [additional-ids.txt](./additional-ids.txt) — additional exact IDs beyond the original IptvX catalogue.
- [epg-url.txt](./epg-url.txt) — TV-box feed URLs.
- [.github/workflows/build-epg.yml](./.github/workflows/build-epg.yml) — scheduled XMLTV build and publishing workflow.

## Public source information

The upstream [iptv-org/epg project](https://github.com/iptv-org/epg) supports custom channel mapping files and generates XMLTV guides from configured source sites. Its [contribution guide](https://github.com/iptv-org/epg/blob/master/CONTRIBUTING.md) explains that the XMLTV channel ID must match the playlist/database channel ID for programme data to link correctly.

EPG.ONE publicly lists full and Russian-language XMLTV feeds and describes its guide coverage and source fallback on its [official site](https://epg.one/). Those external feeds are not used as the output URL for this repository.

## Upstream source catalogues

- [Target playlist](https://github.com/iptv-org/iptv/blob/gh-pages/languages/rus.m3u)
- [IptvX scraper](https://github.com/iptv-org/epg/tree/master/sites/epg.iptvx.one)
- [Mail scraper](https://github.com/iptv-org/epg/tree/master/sites/tv.mail.ru)
- [CTC scraper](https://github.com/iptv-org/epg/tree/master/sites/ctc.ru)
- [GalamTV scraper](https://github.com/iptv-org/epg/tree/master/sites/galamtv.kz)
- [CGates scraper](https://github.com/iptv-org/epg/tree/master/sites/cgates.lt)
- [Telia TV Estonia Russian feed](https://github.com/iptv-org/epg/tree/master/sites/teliatv.ee)
- [Magticom Georgia](https://github.com/iptv-org/epg/tree/master/sites/magticom.ge)
- [Horizon TV Slovakia](https://github.com/iptv-org/epg/tree/master/sites/horizon.tv)
- [Programetv Romania](https://github.com/iptv-org/epg/tree/master/sites/programetv.ro)
- [Swisscom blue TV](https://github.com/iptv-org/epg/tree/master/sites/tv.blue.ch) — RTR Planeta Europe
- [9tv.co.il (Israel)](https://github.com/iptv-org/epg/tree/master/sites/9tv.co.il) — Russian-language Channel 9
