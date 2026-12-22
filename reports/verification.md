# Verification report

- Run: `run-20261221T201459Z`
- Started: 2026-12-21T20:14:59Z (UTC) · Finished: 2026-12-21T20:23:13Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 863

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 2 |
| `GEO_RESTRICTED` | 62 |
| `INVALID_STREAM` | 10 |
| `TIMEOUT` | 34 |
| `UNAVAILABLE` | 151 |
| `UNKNOWN` | 56 |
| `VERIFIED_WORKING` | 548 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:17:34Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 40 ms | 2026-12-21T20:16:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 15 ms | 2026-12-21T20:15:51Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-21T20:19:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 285 ms | 2026-12-21T20:16:32Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2026-12-21T20:15:51Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2026-12-21T20:17:44Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 561 ms | 2026-12-21T20:18:13Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 625 ms | 2026-12-21T20:19:17Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 544 ms | 2026-12-21T20:19:36Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 314 ms | 2026-12-21T20:19:43Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2026-12-21T20:19:48Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2026-12-21T20:19:54Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 116 ms | 2026-12-21T20:19:58Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 131 ms | 2026-12-21T20:20:03Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-21T20:20:08Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2026-12-21T20:20:12Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 234 ms | 2026-12-21T20:18:36Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 281 ms | 2026-12-21T20:18:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 21 ms | 2026-12-21T20:19:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2026-12-21T20:19:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2026-12-21T20:18:36Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 221 ms | 2026-12-21T20:19:22Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 282 ms | 2026-12-21T20:18:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2026-12-21T20:16:05Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2026-12-21T20:16:05Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 373 ms | 2026-12-21T20:17:55Z |  |
| 5 minut tishiny | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:34Z | connection error: ConnectError: All connection attempts failed |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-21T20:15:22Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 1148 ms | 2026-12-21T20:17:34Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 131 ms | 2026-12-21T20:15:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-21T20:17:12Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:14:59Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-21T20:16:18Z |  |
| Abai TV | `UNKNOWN` | 4 | 200 | 538 ms | 2026-12-21T20:18:43Z | request budget exhausted |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2026-12-21T20:14:59Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 94 ms | 2026-12-21T20:18:59Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 1140 ms | 2026-12-21T20:16:40Z |  |
| ACN TV | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2026-12-21T20:15:28Z |  |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 309 ms | 2026-12-21T20:18:08Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:16:26Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2026-12-21T20:18:08Z |  |
| Afontovo | `TIMEOUT` | 2 | – | – | 2026-12-21T20:17:35Z | no response within 10s |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 123 ms | 2026-12-21T20:20:12Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2026-12-21T20:20:17Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2026-12-21T20:17:01Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 417 ms | 2026-12-21T20:16:05Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2026-12-21T20:14:59Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2026-12-21T20:19:26Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 161 ms | 2026-12-21T20:19:40Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 113 ms | 2026-12-21T20:19:00Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2026-12-21T20:18:48Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2026-12-21T20:18:47Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 277 ms | 2026-12-21T20:18:48Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2026-12-21T20:17:24Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 492 ms | 2026-12-21T20:16:20Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2026-12-21T20:16:27Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2026-12-21T20:15:00Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-21T20:15:51Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:19:13Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-21T20:15:01Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:18:41Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `UNAVAILABLE` | 4 | 200 | 75 ms | 2026-12-21T20:17:18Z | connection error: ConnectError |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 1012 ms | 2026-12-21T20:18:08Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2026-12-21T20:16:05Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2026-12-21T20:17:35Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 2365 ms | 2026-12-21T20:19:14Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 2367 ms | 2026-12-21T20:19:45Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 1032 ms | 2026-12-21T20:19:55Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 560 ms | 2026-12-21T20:20:02Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-21T20:20:19Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2026-12-21T20:20:25Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2026-12-21T20:20:32Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2026-12-21T20:20:38Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 458 ms | 2026-12-21T20:20:43Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2026-12-21T20:20:48Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2026-12-21T20:20:59Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 438 ms | 2026-12-21T20:21:10Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 472 ms | 2026-12-21T20:21:14Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 475 ms | 2026-12-21T20:21:19Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 383 ms | 2026-12-21T20:21:23Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 441 ms | 2026-12-21T20:21:28Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2026-12-21T20:21:33Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-21T20:21:38Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2026-12-21T20:21:50Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-21T20:21:43Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2026-12-21T20:21:56Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2026-12-21T20:22:01Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2026-12-21T20:22:12Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 597 ms | 2026-12-21T20:22:23Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 1525 ms | 2026-12-21T20:22:32Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 729 ms | 2026-12-21T20:22:42Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-21T20:22:51Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 620 ms | 2026-12-21T20:23:02Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 607 ms | 2026-12-21T20:23:13Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:16:37Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:18:36Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2026-12-21T20:15:41Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 888 ms | 2026-12-21T20:16:37Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 270 ms | 2026-12-21T20:18:43Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 261 ms | 2026-12-21T20:18:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 282 ms | 2026-12-21T20:19:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:17:46Z | no response within 10s |
| Asharq News | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:45Z | connection error: ConnectError: All connection attempts failed |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:16:55Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 614 ms | 2026-12-21T20:17:36Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2026-12-21T20:19:14Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2026-12-21T20:18:02Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2026-12-21T20:15:51Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 154 ms | 2026-12-21T20:18:13Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-21T20:17:21Z | 480p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 714 ms | 2026-12-21T20:18:48Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 825 ms | 2026-12-21T20:19:24Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:16:12Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2026-12-21T20:19:06Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 74 ms | 2026-12-21T20:15:35Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 373 ms | 2026-12-21T20:16:32Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 274 ms | 2026-12-21T20:16:32Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2026-12-21T20:18:13Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-21T20:15:19Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 1656 ms | 2026-12-21T20:15:29Z |  |
| Bailen TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:53Z | no response within 10s |
| Baku.TV | `UNKNOWN` | 2 | 403 | 27 ms | 2026-12-21T20:15:04Z | HTTP 403 forbidden (could be regional limits or access control) |
| Balabol | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:14Z | connection error: ConnectError: All connection attempts failed |
| Balapan | `UNKNOWN` | 4 | 200 | 545 ms | 2026-12-21T20:18:43Z | request budget exhausted |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2026-12-21T20:15:07Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2026-12-21T20:17:26Z |  |
| BATV Government TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:16Z | connection error: ConnectError: All connection attempts failed |
| BATV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:14Z | connection error: ConnectError: All connection attempts failed |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 538 ms | 2026-12-21T20:18:08Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2026-12-21T20:17:13Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 612 ms | 2026-12-21T20:15:09Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 736 ms | 2026-12-21T20:17:21Z | 450p |
| BIG Civic Channel | `UNKNOWN` | 2 | 403 | 19 ms | 2026-12-21T20:18:15Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 560 ms | 2026-12-21T20:18:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 632 ms | 2026-12-21T20:19:21Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:16:15Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Kids | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:19:05Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Lifestyle | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:19:28Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 242 ms | 2026-12-21T20:18:03Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 54 ms | 2026-12-21T20:18:15Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2026-12-21T20:18:58Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1374 ms | 2026-12-21T20:18:24Z |  |
| Bonce TV | `VERIFIED_WORKING` | 5 | 200 | 204 ms | 2026-12-21T20:15:39Z | 480p |
| Botflix News Network | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:15Z | connection error: ConnectError: All connection attempts failed |
| Botflix Radioo | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:16Z | connection error: ConnectError: All connection attempts failed |
| Botflix TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:33Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:03Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen Süd | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:27Z | connection error: ConnectError: All connection attempts failed |
| BTB Info | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:22Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| BTB | `INVALID_STREAM` | 3 | 200 | 368 ms | 2026-12-21T20:17:21Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 227 ms | 2026-12-21T20:15:35Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:15:22Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2026-12-21T20:15:55Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2026-12-21T20:17:01Z | 720p |
| BX Arts | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:24Z | connection error: ConnectError: All connection attempts failed |
| BX Culture | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:58Z | connection error: ConnectError: All connection attempts failed |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 947 ms | 2026-12-21T20:18:23Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 180 ms | 2026-12-21T20:17:12Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 12 ms | 2026-12-21T20:19:56Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2026-12-21T20:15:01Z |  |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 62 ms | 2026-12-21T20:17:24Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 73 ms | 2026-12-21T20:16:10Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-21T20:15:55Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:17:12Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 216 ms | 2026-12-21T20:15:47Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:15:36Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 151 ms | 2026-12-21T20:15:16Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2026-12-21T20:18:22Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2026-12-21T20:17:08Z | no response within 10s |
| Canal Once | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:46Z | connection error: ConnectError: All connection attempts failed |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2026-12-21T20:15:55Z | 360p |
| Canal Pulpo TV | `UNKNOWN` | 2 | 403 | 136 ms | 2026-12-21T20:15:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2026-12-21T20:15:16Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:16:36Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2026-12-21T20:18:46Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 246 ms | 2026-12-21T20:18:15Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 32 ms | 2026-12-21T20:19:00Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 52 ms | 2026-12-21T20:18:16Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `UNAVAILABLE` | 4 | 200 | 405 ms | 2026-12-21T20:15:29Z | segment: HTTP 404 (stream not found) |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2026-12-21T20:19:01Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 250 ms | 2026-12-21T20:18:10Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2026-12-21T20:19:02Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 33 ms | 2026-12-21T20:15:29Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 654 ms | 2026-12-21T20:15:29Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 395 ms | 2026-12-21T20:15:30Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 37 ms | 2026-12-21T20:15:31Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2026-12-21T20:15:31Z |  |
| Chamber TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:18:44Z | no response within 10s |
| Channel 7 | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:47Z | connection error: ConnectError: All connection attempts failed |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 210 ms | 2026-12-21T20:16:28Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 1019 ms | 2026-12-21T20:16:20Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 165 ms | 2026-12-21T20:18:59Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 3409 ms | 2026-12-21T20:17:48Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:32Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2026-12-21T20:17:55Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:19:08Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 272 ms | 2026-12-21T20:15:13Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 581 ms | 2026-12-21T20:15:17Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:16Z | connection error: ConnectError: All connection attempts failed |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2026-12-21T20:15:08Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2026-12-21T20:16:14Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2026-12-21T20:15:19Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 30 ms | 2026-12-21T20:19:00Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 52 ms | 2026-12-21T20:19:25Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 39 ms | 2026-12-21T20:19:38Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2026-12-21T20:19:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2026-12-21T20:15:56Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-21T20:18:59Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 26 ms | 2026-12-21T20:18:16Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `UNKNOWN` | 2 | 403 | 72 ms | 2026-12-21T20:18:58Z | HTTP 403 forbidden (could be regional limits or access control) |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 142 ms | 2026-12-21T20:19:05Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 306 ms | 2026-12-21T20:19:28Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 370 ms | 2026-12-21T20:19:41Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 307 ms | 2026-12-21T20:19:47Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 421 ms | 2026-12-21T20:19:54Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 599 ms | 2026-12-21T20:17:05Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:31Z | connection error: ConnectError: All connection attempts failed |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2026-12-21T20:18:16Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2026-12-21T20:19:17Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2026-12-21T20:19:33Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:15:03Z | connection error: ConnectError: All connection attempts failed |
| CTB Perth Movies Channel | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:04Z | no response within 10s |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-21T20:15:13Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 417 ms | 2026-12-21T20:15:10Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2026-12-21T20:17:46Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 926 ms | 2026-12-21T20:17:36Z |  |
| Das Erste | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:33Z | connection error: ConnectError: All connection attempts failed |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-21T20:15:42Z | 1080p |
| DBS TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:16:54Z | connection error: ConnectError: All connection attempts failed |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 72 ms | 2026-12-21T20:18:16Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 50 ms | 2026-12-21T20:19:17Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 1057 ms | 2026-12-21T20:16:15Z |  |
| Detroit Channel 10 | `UNKNOWN` | 2 | 403 | 32 ms | 2026-12-21T20:18:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 21 | `UNKNOWN` | 2 | 403 | 93 ms | 2026-12-21T20:19:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 22 | `UNKNOWN` | 2 | 403 | 100 ms | 2026-12-21T20:19:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 68 | `UNKNOWN` | 2 | 403 | 123 ms | 2026-12-21T20:19:42Z | HTTP 403 forbidden (could be regional limits or access control) |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 470 ms | 2026-12-21T20:15:12Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2026-12-21T20:19:33Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2026-12-21T20:19:43Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 800 ms | 2026-12-21T20:17:48Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 1046 ms | 2026-12-21T20:19:15Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 1557 ms | 2026-12-21T20:19:37Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 799 ms | 2026-12-21T20:19:52Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 747 ms | 2026-12-21T20:20:01Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 799 ms | 2026-12-21T20:20:10Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-21T20:20:19Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 785 ms | 2026-12-21T20:20:28Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-21T20:20:38Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2026-12-21T20:20:46Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2026-12-21T20:20:55Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2026-12-21T20:21:04Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 782 ms | 2026-12-21T20:21:13Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 790 ms | 2026-12-21T20:21:21Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2026-12-21T20:21:30Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1427 ms | 2026-12-21T20:15:32Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 723 ms | 2026-12-21T20:17:26Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 131 ms | 2026-12-21T20:15:19Z | 1080p |
| DR1 | `GEO_RESTRICTED` | 2 | 403 | 29 ms | 2026-12-21T20:18:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| DT Play | `VERIFIED_WORKING` | 5 | 200 | 1733 ms | 2026-12-21T20:15:13Z |  |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2026-12-21T20:17:21Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2026-12-21T20:18:11Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 673 ms | 2026-12-21T20:17:07Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 274 ms | 2026-12-21T20:18:33Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2026-12-21T20:18:32Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 129 ms | 2026-12-21T20:18:32Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 1272 ms | 2026-12-21T20:16:40Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 1295 ms | 2026-12-21T20:19:09Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 969 ms | 2026-12-21T20:16:41Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 980 ms | 2026-12-21T20:19:09Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 743 ms | 2026-12-21T20:20:05Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 974 ms | 2026-12-21T20:19:33Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 1001 ms | 2026-12-21T20:19:57Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 1008 ms | 2026-12-21T20:19:46Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 685 ms | 2026-12-21T20:17:18Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2026-12-21T20:17:56Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 479 ms | 2026-12-21T20:17:56Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 28 ms | 2026-12-21T20:19:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 162 ms | 2026-12-21T20:15:47Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2026-12-21T20:15:56Z | 1080p |
| eldo.TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:16:59Z | connection error: ConnectError: All connection attempts failed |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-21T20:15:41Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2026-12-21T20:18:28Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2026-12-21T20:17:51Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2026-12-21T20:17:26Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 378 ms | 2026-12-21T20:19:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2026-12-21T20:18:36Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-21T20:19:22Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-21T20:19:04Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 739 ms | 2026-12-21T20:15:50Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 1058 ms | 2026-12-21T20:19:29Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 109 ms | 2026-12-21T20:19:29Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 172 ms | 2026-12-21T20:19:41Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2026-12-21T20:19:48Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 114 ms | 2026-12-21T20:20:06Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 341 ms | 2026-12-21T20:20:09Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2026-12-21T20:20:00Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 129 ms | 2026-12-21T20:19:05Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-21T20:20:02Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2026-12-21T20:16:06Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2026-12-21T20:19:55Z | 720p |
| Farra Play | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2026-12-21T20:17:24Z |  |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 325 ms | 2026-12-21T20:15:00Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:43Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2026-12-21T20:18:17Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 23 ms | 2026-12-21T20:18:58Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 613 ms | 2026-12-21T20:19:11Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 188 ms | 2026-12-21T20:18:36Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:18Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2026-12-21T20:17:10Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2026-12-21T20:18:17Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 62 ms | 2026-12-21T20:18:17Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2026-12-21T20:19:44Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2026-12-21T20:18:37Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2026-12-21T20:19:36Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2026-12-21T20:19:22Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 494 ms | 2026-12-21T20:17:17Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 628 ms | 2026-12-21T20:15:02Z |  |
| Fun Vision | `UNAVAILABLE` | 3 | 200 | 658 ms | 2026-12-21T20:18:24Z | variant playlist: HTTP 404 (stream not found) |
| FX 1 | `TIMEOUT` | 2 | – | – | 2026-12-21T20:16:33Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 270 ms | 2026-12-21T20:16:33Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2026-12-21T20:17:11Z | 720p |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2026-12-21T20:18:36Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2026-12-21T20:18:17Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2026-12-21T20:19:22Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2026-12-21T20:19:47Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:05Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 387 ms | 2026-12-21T20:15:56Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2026-12-21T20:17:37Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 651 ms | 2026-12-21T20:17:37Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 282 ms | 2026-12-21T20:17:58Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 1169 ms | 2026-12-21T20:15:32Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 678 ms | 2026-12-21T20:16:20Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 1081 ms | 2026-12-21T20:15:32Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2026-12-21T20:18:54Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 814 ms | 2026-12-21T20:15:21Z | 720p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:15:33Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| Harbin Movie Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:19:01Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:15:12Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:59Z | connection error: ConnectError: All connection attempts failed |
| HKTV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:18Z | connection error: ConnectError: All connection attempts failed |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1046 ms | 2026-12-21T20:16:41Z | 352p |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 1194 ms | 2026-12-21T20:16:42Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1626 ms | 2026-12-21T20:16:42Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:16:43Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 937 ms | 2026-12-21T20:16:44Z | 720p |
| HLDG-DTV | `UNKNOWN` | 2 | 403 | 927 ms | 2026-12-21T20:16:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 1702 ms | 2026-12-21T20:16:46Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 1065 ms | 2026-12-21T20:16:48Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1786 ms | 2026-12-21T20:16:49Z |  |
| HOY TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:38Z | connection error: ConnectError: All connection attempts failed |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2026-12-21T20:17:18Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2026-12-21T20:15:57Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 578 ms | 2026-12-21T20:15:33Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2026-12-21T20:17:27Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2026-12-21T20:15:39Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 366 ms | 2026-12-21T20:18:06Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1288 ms | 2026-12-21T20:16:20Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 25 ms | 2026-12-21T20:16:10Z |  |
| ICONE TV | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2026-12-21T20:15:12Z |  |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:05Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 484 ms | 2026-12-21T20:18:12Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2026-12-21T20:17:58Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2026-12-21T20:16:10Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-21T20:17:27Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2026-12-21T20:19:13Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 277 ms | 2026-12-21T20:18:40Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 28 ms | 2026-12-21T20:16:22Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2026-12-21T20:15:58Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 823 ms | 2026-12-21T20:17:28Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 625 ms | 2026-12-21T20:16:09Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2026-12-21T20:18:12Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:19:28Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 490 ms | 2026-12-21T20:18:06Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 855 ms | 2026-12-21T20:17:37Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:19:39Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:19:45Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2026-12-21T20:15:02Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 594 ms | 2026-12-21T20:19:29Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 409 ms | 2026-12-21T20:15:41Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 1133 ms | 2026-12-21T20:15:33Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2026-12-21T20:17:14Z |  |
| Jingmen Comprehensive News Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:15:34Z | connection error: ConnectError: All connection attempts failed |
| Jogja TV | `UNAVAILABLE` | 2 | 404 | 4401 ms | 2026-12-21T20:16:16Z | HTTP 404 (stream not found) |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2026-12-21T20:16:35Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 294 ms | 2026-12-21T20:15:36Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 642 ms | 2026-12-21T20:16:37Z |  |
| Kan 11 | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:39Z | connection error: ConnectError: All connection attempts failed |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:15:08Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 354 ms | 2026-12-21T20:18:55Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 325 ms | 2026-12-21T20:17:06Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 427 ms | 2026-12-21T20:17:28Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2026-12-21T20:18:08Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2026-12-21T20:18:40Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:15:28Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:34Z | connection error: ConnectError: All connection attempts failed |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 50 ms | 2026-12-21T20:15:18Z |  |
| Kriti TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:37Z | connection error: ConnectError: All connection attempts failed |
| KTK | `TIMEOUT` | 2 | – | – | 2026-12-21T20:16:52Z | no response within 10s |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 1326 ms | 2026-12-21T20:16:49Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2026-12-21T20:18:08Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 79 ms | 2026-12-21T20:17:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 627 ms | 2026-12-21T20:18:37Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2026-12-21T20:19:52Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-21T20:19:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-21T20:19:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 22 ms | 2026-12-21T20:19:55Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 21 ms | 2026-12-21T20:16:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 18 ms | 2026-12-21T20:19:04Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 31 ms | 2026-12-21T20:18:36Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 206 ms | 2026-12-21T20:17:19Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 56 ms | 2026-12-21T20:19:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| Laboral TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:15:18Z | DNS resolution failed for tv.laboralsst.com.br: [Errno -2] Name or service not known |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 214 ms | 2026-12-21T20:18:18Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 1926 ms | 2026-12-21T20:18:23Z | 1080p |
| Larivision TV | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2026-12-21T20:15:47Z |  |
| Laura Dave Media TV | `UNAVAILABLE` | 4 | 200 | 572 ms | 2026-12-21T20:15:29Z | segment: HTTP 404 (stream not found) |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 38 ms | 2026-12-21T20:18:18Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `UNAVAILABLE` | 3 | 200 | 29 ms | 2026-12-21T20:16:06Z | connection error: ConnectError |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:46Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 263 ms | 2026-12-21T20:16:11Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2026-12-21T20:15:22Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 239 ms | 2026-12-21T20:18:18Z | HTTP 404 (stream not found) |
| LIVExLIVE | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:18Z | connection error: ConnectError: All connection attempts failed |
| Love TV | `UNAVAILABLE` | 2 | 404 | 302 ms | 2026-12-21T20:19:40Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2026-12-21T20:16:58Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 167 ms | 2026-12-21T20:19:09Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2026-12-21T20:19:30Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2026-12-21T20:19:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-21T20:19:46Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:16:59Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2026-12-21T20:18:44Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2026-12-21T20:15:48Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 285 ms | 2026-12-21T20:16:59Z | 720p |
| M-Net HD | `UNAVAILABLE` | 2 | 500 | 423 ms | 2026-12-21T20:17:06Z | HTTP 500 (server error) |
| M-Net Info | `UNAVAILABLE` | 2 | 500 | 435 ms | 2026-12-21T20:19:12Z | HTTP 500 (server error) |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 390 ms | 2026-12-21T20:17:07Z | unexpected content type text/html |
| M-Net Sport | `UNAVAILABLE` | 2 | 500 | 435 ms | 2026-12-21T20:19:31Z | HTTP 500 (server error) |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2026-12-21T20:17:10Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 134 ms | 2026-12-21T20:16:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 26 ms | 2026-12-21T20:15:43Z | HTTP 403 forbidden (could be regional limits or access control) |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2026-12-21T20:15:08Z | 1080p |
| Maxima TV | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2026-12-21T20:18:22Z |  |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 472 ms | 2026-12-21T20:15:18Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 442 ms | 2026-12-21T20:17:49Z |  |
| MDR Sachsen | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:35Z | connection error: ConnectError: All connection attempts failed |
| MDR Sachsen-Anhalt | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:35Z | connection error: ConnectError: All connection attempts failed |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 269 ms | 2026-12-21T20:18:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-21T20:15:02Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-21T20:16:33Z |  |
| Metaleitor TV | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2026-12-21T20:19:00Z |  |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 671 ms | 2026-12-21T20:15:22Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2026-12-21T20:17:20Z |  |
| Mir Belogorya | `VERIFIED_WORKING` | 5 | 200 | 814 ms | 2026-12-21T20:17:38Z | 1080p |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 1013 ms | 2026-12-21T20:17:08Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 3416 ms | 2026-12-21T20:19:12Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 1093 ms | 2026-12-21T20:19:37Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 685 ms | 2026-12-21T20:19:52Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 292 ms | 2026-12-21T20:17:59Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 442 ms | 2026-12-21T20:17:01Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-21T20:19:11Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 596 ms | 2026-12-21T20:17:02Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-21T20:15:36Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2026-12-21T20:17:01Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 876 ms | 2026-12-21T20:16:15Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2026-12-21T20:17:51Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 827 ms | 2026-12-21T20:16:40Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2026-12-21T20:18:19Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 362 ms | 2026-12-21T20:16:10Z | 1080p |
| Nanduti | `UNKNOWN` | 2 | 403 | 90 ms | 2026-12-21T20:17:26Z | HTTP 403 forbidden (could be regional limits or access control) |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 437 ms | 2026-12-21T20:17:38Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 554 ms | 2026-12-21T20:16:02Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-21T20:19:45Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2026-12-21T20:17:29Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 137 ms | 2026-12-21T20:18:19Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 206 ms | 2026-12-21T20:19:19Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 44 ms | 2026-12-21T20:19:34Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 620 ms | 2026-12-21T20:18:19Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2026-12-21T20:16:03Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2026-12-21T20:15:43Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:03Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Niedersachsen | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:27Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Schleswig-Holstein | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:38Z | connection error: ConnectError: All connection attempts failed |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2026-12-21T20:18:39Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2026-12-21T20:18:40Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 828 ms | 2026-12-21T20:19:02Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 835 ms | 2026-12-21T20:15:34Z |  |
| Nevskiy | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:32Z | connection error: ConnectError: All connection attempts failed |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-21T20:15:01Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2026-12-21T20:17:11Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2026-12-21T20:18:42Z | 720p |
| NickOnline | `INVALID_STREAM` | 3 | 218 | 122 ms | 2026-12-21T20:15:18Z | manifest: body does not start with #EXTM3U |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 959 ms | 2026-12-21T20:16:04Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 442 ms | 2026-12-21T20:18:36Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2026-12-21T20:15:14Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 594 ms | 2026-12-21T20:17:32Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 33 ms | 2026-12-21T20:18:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 596 ms | 2026-12-21T20:15:45Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 198 ms | 2026-12-21T20:19:19Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2026-12-21T20:19:34Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2026-12-21T20:19:43Z |  |
| NTD TV | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-21T20:18:19Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 129 ms | 2026-12-21T20:17:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 143 ms | 2026-12-21T20:19:31Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 93 ms | 2026-12-21T20:19:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 128 ms | 2026-12-21T20:19:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2026-12-21T20:16:00Z | 1080p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2026-12-21T20:16:00Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 523 ms | 2026-12-21T20:15:46Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 370 ms | 2026-12-21T20:15:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 372 ms | 2026-12-21T20:19:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 809 ms | 2026-12-21T20:16:23Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-21T20:17:20Z | 1080p |
| ONE | `GEO_RESTRICTED` | 2 | 403 | 224 ms | 2026-12-21T20:18:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 183 ms | 2026-12-21T20:19:43Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 867 ms | 2026-12-21T20:18:07Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 675 ms | 2026-12-21T20:14:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 548 ms | 2026-12-21T20:14:59Z |  |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 1123 ms | 2026-12-21T20:14:59Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 523 ms | 2026-12-21T20:15:23Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 1923 ms | 2026-12-21T20:16:50Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2026-12-21T20:16:34Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2026-12-21T20:16:54Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 1114 ms | 2026-12-21T20:16:08Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2026-12-21T20:18:19Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-21T20:15:21Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 644 ms | 2026-12-21T20:17:26Z | 1080p |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2026-12-21T20:19:02Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2026-12-21T20:16:16Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 44 ms | 2026-12-21T20:19:44Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2026-12-21T20:19:50Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2026-12-21T20:19:20Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 54 ms | 2026-12-21T20:19:36Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2026-12-21T20:18:20Z | 720p |
| PBS | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:19Z | connection error: ConnectError: All connection attempts failed |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 627 ms | 2026-12-21T20:16:36Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 560 ms | 2026-12-21T20:19:08Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2026-12-21T20:19:31Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2026-12-21T20:18:07Z | no response within 10s |
| Perviy otdel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:42Z | connection error: ConnectError: All connection attempts failed |
| Pes | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:47Z | connection error: ConnectError: All connection attempts failed |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 274 ms | 2026-12-21T20:18:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:43Z | connection error: ConnectError: All connection attempts failed |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2026-12-21T20:14:59Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 950 ms | 2026-12-21T20:15:41Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-21T20:17:59Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 1338 ms | 2026-12-21T20:19:15Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 1307 ms | 2026-12-21T20:19:37Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 791 ms | 2026-12-21T20:19:48Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-21T20:19:57Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 836 ms | 2026-12-21T20:20:04Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2026-12-21T20:20:11Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-21T20:16:37Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2026-12-21T20:16:24Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 427 ms | 2026-12-21T20:17:02Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:02Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2026-12-21T20:18:48Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-21T20:19:23Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-21T20:19:37Z |  |
| Qmusic | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:14Z | connection error: ConnectError: All connection attempts failed |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2026-12-21T20:16:52Z | no response within 10s |
| QPVN | `VERIFIED_WORKING` | 5 | 200 | 1397 ms | 2026-12-21T20:18:23Z | 1080p |
| QTV Gambia | `TIMEOUT` | 2 | – | – | 2026-12-21T20:16:08Z | no response within 10s |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 175 ms | 2026-12-21T20:17:47Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 12 ms | 2026-12-21T20:19:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 931 ms | 2026-12-21T20:17:15Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 2318 ms | 2026-12-21T20:16:11Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-21T20:16:36Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 751 ms | 2026-12-21T20:15:24Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2026-12-21T20:17:15Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 629 ms | 2026-12-21T20:17:22Z | 1080p |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 218 ms | 2026-12-21T20:19:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 242 ms | 2026-12-21T20:19:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 141 ms | 2026-12-21T20:16:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 186 ms | 2026-12-21T20:16:36Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 127 ms | 2026-12-21T20:19:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 237 ms | 2026-12-21T20:19:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 158 ms | 2026-12-21T20:19:48Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 18 ms | 2026-12-21T20:18:41Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 174 ms | 2026-12-21T20:19:53Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 172 ms | 2026-12-21T20:19:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 124 ms | 2026-12-21T20:19:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 143 ms | 2026-12-21T20:19:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 138 ms | 2026-12-21T20:19:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:16:15Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2026-12-21T20:18:20Z | 1080p |
| rbb Fernsehen Berlin | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:35Z | connection error: ConnectError: All connection attempts failed |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 280 ms | 2026-12-21T20:18:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `VERIFIED_WORKING` | 5 | 200 | 547 ms | 2026-12-21T20:17:38Z | 576p |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2026-12-21T20:18:20Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2026-12-21T20:17:29Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 117 ms | 2026-12-21T20:14:59Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2026-12-21T20:18:35Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-21T20:16:08Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-21T20:19:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 582 ms | 2026-12-21T20:19:54Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `UNKNOWN` | 2 | 403 | 57 ms | 2026-12-21T20:18:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 102 ms | 2026-12-21T20:18:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 155 ms | 2026-12-21T20:16:59Z | 1080p |
| RTL Tele Letzebuerg | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:00Z | connection error: ConnectError: All connection attempts failed |
| RTL Web Radio TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:00Z | connection error: ConnectError: All connection attempts failed |
| RTL Zwee | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:09Z | connection error: ConnectError: All connection attempts failed |
| RTM+ | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:41Z | no response within 10s |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 1047 ms | 2026-12-21T20:15:08Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 736 ms | 2026-12-21T20:15:08Z | 480p |
| RTRS plus | `UNKNOWN` | 3 | 200 | 639 ms | 2026-12-21T20:15:05Z | variant playlist: HTTP 403 forbidden (could be regional limits or access control) |
| RTRS TV | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2026-12-21T20:15:06Z |  |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2026-12-21T20:17:15Z | 1080p |
| RTV Noord | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:46Z | connection error: ConnectError: All connection attempts failed |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 841 ms | 2026-12-21T20:17:32Z |  |
| RTV Utrecht | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2026-12-21T20:18:47Z | 1080p |
| RTV Zenica | `UNAVAILABLE` | 2 | 404 | 567 ms | 2026-12-21T20:15:07Z | HTTP 404 (stream not found) |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 1033 ms | 2026-12-21T20:17:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 105 ms | 2026-12-21T20:16:29Z | 1080p |
| S4C | `GEO_RESTRICTED` | 2 | 403 | 61 ms | 2026-12-21T20:18:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 919 ms | 2026-12-21T20:16:16Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 863 ms | 2026-12-21T20:17:41Z | 1080p |
| Samarra TV | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2026-12-21T20:16:29Z | 576p |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 1087 ms | 2026-12-21T20:18:39Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 1094 ms | 2026-12-21T20:19:23Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2026-12-21T20:15:21Z |  |
| Señal Colombia | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:31Z | connection error: ConnectError: All connection attempts failed |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 393 ms | 2026-12-21T20:18:42Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 701 ms | 2026-12-21T20:17:29Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 452 ms | 2026-12-21T20:14:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 188 ms | 2026-12-21T20:18:20Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:14:59Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2026-12-21T20:16:31Z | 1080p |
| Shandong TV Life Channel | `GEO_RESTRICTED` | 2 | 403 | 4 ms | 2026-12-21T20:15:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shandong TV Qilu Channel | `GEO_RESTRICTED` | 2 | 403 | 5 ms | 2026-12-21T20:19:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 671 ms | 2026-12-21T20:17:41Z | 1080p |
| Shef | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:53Z | connection error: ConnectError: All connection attempts failed |
| Sheffield Live TV | `UNAVAILABLE` | 2 | 404 | 320 ms | 2026-12-21T20:18:12Z | HTTP 404 (stream not found) |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2026-12-21T20:16:12Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 216 ms | 2026-12-21T20:15:05Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 613 ms | 2026-12-21T20:15:40Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 872 ms | 2026-12-21T20:18:07Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 905 ms | 2026-12-21T20:19:03Z |  |
| Skoraya pomoshch | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:55Z | connection error: ConnectError: All connection attempts failed |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-21T20:14:59Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2026-12-21T20:14:59Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 636 ms | 2026-12-21T20:18:03Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 1006 ms | 2026-12-21T20:16:34Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2026-12-21T20:15:24Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2026-12-21T20:16:08Z |  |
| Sonovision | `VERIFIED_WORKING` | 5 | 200 | 719 ms | 2026-12-21T20:15:49Z | 614p |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2026-12-21T20:19:49Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:00Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNKNOWN` | 2 | 403 | 16 ms | 2026-12-21T20:18:59Z | HTTP 403 forbidden (could be regional limits or access control) |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2026-12-21T20:18:37Z |  |
| Stingray Classica | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2026-12-21T20:15:21Z | 1080p |
| Stingray DJAZZ | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2026-12-21T20:19:01Z | 1080p |
| Stingray Everything '80s | `VERIFIED_WORKING` | 5 | 200 | 38 ms | 2026-12-21T20:19:26Z | 1080p |
| Stingray Hit List | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2026-12-21T20:19:39Z | 1080p |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2026-12-21T20:19:45Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 51 ms | 2026-12-21T20:19:52Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 28 ms | 2026-12-21T20:19:56Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2026-12-21T20:19:58Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 23 ms | 2026-12-21T20:20:02Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2026-12-21T20:20:05Z | 1080p |
| Stingray The Spa | `VERIFIED_WORKING` | 5 | 200 | 66 ms | 2026-12-21T20:20:08Z | 1080p |
| Stingray Today's K-Pop | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2026-12-21T20:20:11Z | 1080p |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1287 ms | 2026-12-21T20:17:49Z | 1080p |
| Streekstad Central | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:15Z | connection error: ConnectError: All connection attempts failed |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-21T20:19:28Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2026-12-21T20:19:01Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2026-12-21T20:18:53Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 21 ms | 2026-12-21T20:19:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 22 ms | 2026-12-21T20:19:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:15:02Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV Australian | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:00Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV European | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:19:25Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Baden-Württemberg | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:35Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Rheinland-Pfalz | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:35Z | connection error: ConnectError: All connection attempts failed |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 279 ms | 2026-12-21T20:19:52Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2026-12-21T20:15:02Z |  |
| tagesschau24 | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:33Z | connection error: ConnectError: All connection attempts failed |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 167 ms | 2026-12-21T20:16:55Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 1350 ms | 2026-12-21T20:18:23Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2026-12-21T20:19:05Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 248 ms | 2026-12-21T20:19:29Z | 720p |
| TBCN | `UNKNOWN` | 2 | 403 | 24 ms | 2026-12-21T20:18:21Z | HTTP 403 forbidden (could be regional limits or access control) |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 1374 ms | 2026-12-21T20:16:51Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 395 ms | 2026-12-21T20:17:32Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2026-12-21T20:19:13Z | no response within 10s |
| TDM Information | `TIMEOUT` | 2 | – | – | 2026-12-21T20:19:43Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2026-12-21T20:20:53Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2026-12-21T20:20:06Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2026-12-21T20:20:30Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-21T20:16:01Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 829 ms | 2026-12-21T20:17:29Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 539 ms | 2026-12-21T20:17:31Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 340 ms | 2026-12-21T20:16:11Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-21T20:19:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:16:07Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 1026 ms | 2026-12-21T20:18:07Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:20Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 31 ms | 2026-12-21T20:18:36Z | HTTP 400 |
| TeleMia Extra | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2026-12-21T20:19:08Z |  |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 414 ms | 2026-12-21T20:16:36Z |  |
| Telemotril | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2026-12-21T20:16:01Z | 1080p |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 972 ms | 2026-12-21T20:16:36Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 73 ms | 2026-12-21T20:18:21Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:07Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2026-12-21T20:17:22Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2026-12-21T20:17:31Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 426 ms | 2026-12-21T20:17:02Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:16:37Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2026-12-21T20:18:01Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 1850 ms | 2026-12-21T20:18:23Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 822 ms | 2026-12-21T20:17:49Z | 1080p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2026-12-21T20:19:25Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 690 ms | 2026-12-21T20:16:24Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 727 ms | 2026-12-21T20:16:15Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 553 ms | 2026-12-21T20:16:01Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 352 ms | 2026-12-21T20:19:19Z | HTTP 401 (authentication required) |
| TJK TV | `VERIFIED_WORKING` | 5 | 200 | 898 ms | 2026-12-21T20:18:01Z | 1080p |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2026-12-21T20:16:08Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2026-12-21T20:19:10Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 31 ms | 2026-12-21T20:19:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 760 ms | 2026-12-21T20:17:49Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-21T20:17:07Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 874 ms | 2026-12-21T20:19:08Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 383 ms | 2026-12-21T20:17:20Z | 1080p |
| TRT 1 | `VERIFIED_WORKING` | 5 | 200 | 154 ms | 2026-12-21T20:18:53Z | 1440p |
| TRT 2 | `UNAVAILABLE` | 4 | 200 | 358 ms | 2026-12-21T20:18:55Z | segment: HTTP 404 (stream not found) |
| TRT Arabi | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:54Z | connection error: ConnectError: All connection attempts failed |
| TRT Avaz | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:55Z | connection error: ConnectError: All connection attempts failed |
| TRT Belgesel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:53Z | connection error: ConnectError: All connection attempts failed |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 455 ms | 2026-12-21T20:18:53Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 1215 ms | 2026-12-21T20:18:54Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 1095 ms | 2026-12-21T20:18:56Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:56Z | connection error: ConnectError: All connection attempts failed |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 116 ms | 2026-12-21T20:18:53Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2026-12-21T20:18:57Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 145 ms | 2026-12-21T20:18:54Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2026-12-21T20:18:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2026-12-21T20:18:57Z | 1440p |
| TRT World | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:53Z | connection error: ConnectError: All connection attempts failed |
| TSV | `UNKNOWN` | 2 | 403 | 795 ms | 2026-12-21T20:17:04Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-21T20:18:02Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-21T20:15:46Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 175 ms | 2026-12-21T20:18:25Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 122 ms | 2026-12-21T20:17:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:19Z | no response within 10s |
| TV Câmara | `VERIFIED_WORKING` | 5 | 200 | 692 ms | 2026-12-21T20:18:25Z | 1080p |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 642 ms | 2026-12-21T20:15:48Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 866 ms | 2026-12-21T20:15:19Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2026-12-21T20:18:02Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 387 ms | 2026-12-21T20:17:32Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 452 ms | 2026-12-21T20:15:50Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2026-12-21T20:17:46Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 678 ms | 2026-12-21T20:17:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 589 ms | 2026-12-21T20:17:33Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 496 ms | 2026-12-21T20:17:43Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2026-12-21T20:17:15Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 718 ms | 2026-12-21T20:15:25Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2026-12-21T20:15:08Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2026-12-21T20:18:26Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:15:02Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 331 ms | 2026-12-21T20:17:44Z | 480p |
| TV2000 | `INVALID_STREAM` | 3 | 200 | 50 ms | 2026-12-21T20:18:41Z | manifest: variant playlist is another master playlist |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 58 ms | 2026-12-21T20:18:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 131 ms | 2026-12-21T20:16:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 46 ms | 2026-12-21T20:19:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 42 ms | 2026-12-21T20:19:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 41 ms | 2026-12-21T20:19:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 60 ms | 2026-12-21T20:19:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2026-12-21T20:19:48Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 786 ms | 2026-12-21T20:18:07Z | HTTP 404 (stream not found) |
| TVC Benin | `VERIFIED_WORKING` | 5 | 200 | 426 ms | 2026-12-21T20:15:12Z | 720p |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 308 ms | 2026-12-21T20:18:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 308 ms | 2026-12-21T20:19:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 298 ms | 2026-12-21T20:19:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2026-12-21T20:18:46Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2026-12-21T20:19:04Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 116 ms | 2026-12-21T20:19:28Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 614 ms | 2026-12-21T20:19:50Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 314 ms | 2026-12-21T20:19:40Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 1191 ms | 2026-12-21T20:18:28Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 20 ms | 2026-12-21T20:19:45Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 374 ms | 2026-12-21T20:17:24Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2026-12-21T20:17:24Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 3900 ms | 2026-12-21T20:16:16Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2026-12-21T20:15:19Z |  |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 1267 ms | 2026-12-21T20:17:10Z |  |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2026-12-21T20:19:05Z | 720p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 212 ms | 2026-12-21T20:18:48Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-21T20:18:49Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 198 ms | 2026-12-21T20:18:50Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 33 ms | 2026-12-21T20:18:51Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2026-12-21T20:18:51Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 223 ms | 2026-12-21T20:18:50Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2026-12-21T20:18:50Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 212 ms | 2026-12-21T20:18:45Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 248 ms | 2026-12-21T20:18:52Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2026-12-21T20:18:52Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2026-12-21T20:18:38Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 527 ms | 2026-12-21T20:19:23Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 346 ms | 2026-12-21T20:17:15Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 36 ms | 2026-12-21T20:19:12Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 362 ms | 2026-12-21T20:19:31Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `UNKNOWN` | 4 | 200 | 166 ms | 2026-12-21T20:19:41Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 152 ms | 2026-12-21T20:19:47Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 123 ms | 2026-12-21T20:19:53Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 8 ms | 2026-12-21T20:19:56Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 170 ms | 2026-12-21T20:19:58Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 287 ms | 2026-12-21T20:20:00Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2026-12-21T20:17:16Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 152 ms | 2026-12-21T20:20:03Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 263 ms | 2026-12-21T20:20:05Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2026-12-21T20:15:26Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 747 ms | 2026-12-21T20:16:54Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 117 ms | 2026-12-21T20:17:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 254 ms | 2026-12-21T20:18:42Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:10Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:17:43Z | no response within 10s |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2026-12-21T20:17:04Z | 1080p |
| UTV | `TIMEOUT` | 2 | – | – | 2026-12-21T20:15:50Z | no response within 10s |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2026-12-21T20:15:51Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 429 ms | 2026-12-21T20:19:03Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 338 ms | 2026-12-21T20:19:28Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-21T20:19:41Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 652 ms | 2026-12-21T20:16:02Z |  |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 713 ms | 2026-12-21T20:17:01Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 578 ms | 2026-12-21T20:16:36Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 817 ms | 2026-12-21T20:16:25Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:17:43Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 656 ms | 2026-12-21T20:17:04Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 643 ms | 2026-12-21T20:18:38Z | 720p |
| VSCTV | `UNKNOWN` | 2 | 403 | 16 ms | 2026-12-21T20:18:21Z | HTTP 403 forbidden (could be regional limits or access control) |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 843 ms | 2026-12-21T20:17:17Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 527 ms | 2026-12-21T20:15:27Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-21T20:16:25Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 234 ms | 2026-12-21T20:18:21Z | 1080p |
| WDR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:35Z | connection error: ConnectError: All connection attempts failed |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:21Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-21T20:19:34Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 268 ms | 2026-12-21T20:19:44Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 155 ms | 2026-12-21T20:19:17Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 425 ms | 2026-12-21T20:19:52Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 33 ms | 2026-12-21T20:18:58Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 431 ms | 2026-12-21T20:18:22Z | unsafe URL in manifest: port 3594 not allowed |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2026-12-21T20:15:01Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2026-12-21T20:19:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 29 ms | 2026-12-21T20:18:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 44 ms | 2026-12-21T20:19:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2026-12-21T20:15:47Z | 720p |
| YourTime TV | `INVALID_STREAM` | 3 | 200 | 283 ms | 2026-12-21T20:16:35Z | unexpected content type text/html |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 142 ms | 2026-12-21T20:19:54Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 43 ms | 2026-12-21T20:19:57Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:07Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-21T20:18:02Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 1005 ms | 2026-12-21T20:16:25Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 952 ms | 2026-12-21T20:19:06Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 892 ms | 2026-12-21T20:19:32Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 265 ms | 2026-12-21T20:18:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:34Z | connection error: ConnectError: All connection attempts failed |
| ZDFneo | `UNAVAILABLE` | 2 | – | – | 2026-12-21T20:18:35Z | connection error: ConnectError: All connection attempts failed |
| ZenLIFE by Stingray | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2026-12-21T20:20:14Z | 1080p |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 414 ms | 2026-12-21T20:17:17Z | HTTP 404 (stream not found) |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 949 ms | 2026-12-21T20:19:45Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-21T20:17:09Z |  |

## Changes since the previous run

Compared with the run at 2026-12-21T10:43:39Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 1 |
| Duplicates removed | 0 |
| Newly failing | 8 |
| Newly quarantined | 2 |
| Restored (verified again after quarantine) | 1 |
| Removed from publication | 0 |

Published 667 · verified playlist 572 · quarantined 181 · pending authorization 5 · integrity OK. Details: `reports/changes.md`.

Tiers: official 667 (572 verified) · community 4002 verified / 453 untested · free VOD 10067 items.

**Needs attention:**

- 2 channel(s) newly quarantined (failing repeatedly)
