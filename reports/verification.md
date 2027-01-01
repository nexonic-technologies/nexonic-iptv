# Verification report

- Run: `run-20270101T003442Z`
- Started: 2027-01-01T00:34:42Z (UTC) · Finished: 2027-01-01T00:41:30Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 873

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 3 |
| `GEO_RESTRICTED` | 69 |
| `INVALID_STREAM` | 14 |
| `TIMEOUT` | 28 |
| `UNAVAILABLE` | 95 |
| `UNKNOWN` | 60 |
| `VERIFIED_WORKING` | 604 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:37:13Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 43 ms | 2027-01-01T00:36:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 12 ms | 2027-01-01T00:35:32Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 9 ms | 2027-01-01T00:38:39Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2027-01-01T00:36:09Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-01T00:35:32Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 319 ms | 2027-01-01T00:37:22Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 648 ms | 2027-01-01T00:37:47Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2027-01-01T00:38:56Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 604 ms | 2027-01-01T00:39:13Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 353 ms | 2027-01-01T00:39:20Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2027-01-01T00:39:27Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 109 ms | 2027-01-01T00:39:33Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 113 ms | 2027-01-01T00:39:38Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2027-01-01T00:39:42Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2027-01-01T00:39:47Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2027-01-01T00:39:50Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 24 ms | 2027-01-01T00:38:08Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 146 ms | 2027-01-01T00:38:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2027-01-01T00:39:13Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 19 ms | 2027-01-01T00:39:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2027-01-01T00:38:09Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2027-01-01T00:39:00Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 279 ms | 2027-01-01T00:38:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2027-01-01T00:35:43Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2027-01-01T00:35:44Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2027-01-01T00:37:28Z |  |
| 5 minut tishiny | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2027-01-01T00:37:13Z | 720p |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2027-01-01T00:35:05Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 975 ms | 2027-01-01T00:37:14Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 27 ms | 2027-01-01T00:35:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2027-01-01T00:36:50Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:34:42Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 1031 ms | 2027-01-01T00:35:56Z |  |
| Abai TV | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2027-01-01T00:38:18Z | 1080p |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2027-01-01T00:34:42Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 42 ms | 2027-01-01T00:38:34Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 831 ms | 2027-01-01T00:36:19Z |  |
| ACN TV | `INVALID_STREAM` | 4 | 200 | 157 ms | 2027-01-01T00:35:10Z | segment bytes are not a recognised media container |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 220 ms | 2027-01-01T00:37:42Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:36:03Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 425 ms | 2027-01-01T00:37:43Z |  |
| Afontovo | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:37:14Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2027-01-01T00:40:01Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2027-01-01T00:40:05Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2027-01-01T00:36:38Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2027-01-01T00:35:44Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2027-01-01T00:34:42Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2027-01-01T00:39:02Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2027-01-01T00:39:17Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2027-01-01T00:38:35Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 252 ms | 2027-01-01T00:38:21Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 264 ms | 2027-01-01T00:38:21Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 252 ms | 2027-01-01T00:38:22Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 429 ms | 2027-01-01T00:37:02Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2027-01-01T00:35:56Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 414 ms | 2027-01-01T00:36:03Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 472 ms | 2027-01-01T00:34:43Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2027-01-01T00:35:33Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:38:52Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2027-01-01T00:34:44Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:38:15Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2027-01-01T00:36:56Z | 720p |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 942 ms | 2027-01-01T00:37:43Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2027-01-01T00:35:44Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2027-01-01T00:37:14Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2027-01-01T00:38:52Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 542 ms | 2027-01-01T00:39:12Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-01T00:39:23Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 604 ms | 2027-01-01T00:39:35Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2027-01-01T00:39:42Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2027-01-01T00:39:48Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-01T00:39:53Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2027-01-01T00:39:57Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2027-01-01T00:40:01Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2027-01-01T00:40:04Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2027-01-01T00:40:08Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2027-01-01T00:40:12Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2027-01-01T00:40:16Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T00:40:20Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2027-01-01T00:40:27Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2027-01-01T00:40:32Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2027-01-01T00:40:36Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2027-01-01T00:40:39Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2027-01-01T00:40:52Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2027-01-01T00:40:48Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 364 ms | 2027-01-01T00:40:56Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 449 ms | 2027-01-01T00:40:59Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 452 ms | 2027-01-01T00:41:05Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2027-01-01T00:41:12Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2027-01-01T00:41:15Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2027-01-01T00:41:19Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2027-01-01T00:41:23Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 283 ms | 2027-01-01T00:41:27Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 278 ms | 2027-01-01T00:41:30Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:36:17Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:38:09Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2027-01-01T00:35:24Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 777 ms | 2027-01-01T00:36:18Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 253 ms | 2027-01-01T00:38:17Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 346 ms | 2027-01-01T00:38:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 275 ms | 2027-01-01T00:38:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:37:23Z | no response within 10s |
| Asharq News | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2027-01-01T00:37:23Z | 1080p |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:36:35Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2027-01-01T00:37:15Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 643 ms | 2027-01-01T00:38:52Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 221 ms | 2027-01-01T00:37:37Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2027-01-01T00:35:33Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 162 ms | 2027-01-01T00:37:47Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 24 ms | 2027-01-01T00:36:59Z | 720p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 770 ms | 2027-01-01T00:38:24Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 425 ms | 2027-01-01T00:39:02Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:35:52Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2027-01-01T00:38:43Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 21 ms | 2027-01-01T00:35:19Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2027-01-01T00:36:09Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2027-01-01T00:36:10Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 338 ms | 2027-01-01T00:37:47Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 86 ms | 2027-01-01T00:35:00Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 1224 ms | 2027-01-01T00:35:11Z |  |
| Bailen TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:35:34Z | no response within 10s |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 292 ms | 2027-01-01T00:34:48Z | 1080p |
| Balabol | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2027-01-01T00:38:52Z | 720p |
| Balapan | `VERIFIED_WORKING` | 5 | 200 | 567 ms | 2027-01-01T00:38:18Z | 1080p |
| Balastan | `VERIFIED_WORKING` | 5 | 200 | 589 ms | 2027-01-01T00:36:16Z |  |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2027-01-01T00:34:50Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2027-01-01T00:37:05Z |  |
| BATV Government TV | `UNKNOWN` | 2 | 403 | 13 ms | 2027-01-01T00:38:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| BATV | `UNKNOWN` | 2 | 403 | 15 ms | 2027-01-01T00:37:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2027-01-01T00:37:42Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-01T00:36:50Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2027-01-01T00:34:53Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 724 ms | 2027-01-01T00:36:59Z | 450p |
| BIG Civic Channel | `UNKNOWN` | 2 | 403 | 19 ms | 2027-01-01T00:37:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 558 ms | 2027-01-01T00:37:55Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 569 ms | 2027-01-01T00:38:59Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `INVALID_STREAM` | 3 | 200 | 236 ms | 2027-01-01T00:35:54Z | unexpected content type text/html |
| Biznet Kids | `INVALID_STREAM` | 3 | 200 | 227 ms | 2027-01-01T00:38:41Z | unexpected content type text/html |
| Biznet Lifestyle | `INVALID_STREAM` | 3 | 200 | 225 ms | 2027-01-01T00:39:06Z | unexpected content type text/html |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2027-01-01T00:37:37Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 66 ms | 2027-01-01T00:37:48Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2027-01-01T00:38:33Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1391 ms | 2027-01-01T00:37:58Z |  |
| Bonce TV | `UNAVAILABLE` | 2 | 404 | 94 ms | 2027-01-01T00:35:22Z | HTTP 404 (stream not found) |
| Botflix Kids | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2027-01-01T00:39:39Z | 1080p |
| Botflix News Network | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2027-01-01T00:39:34Z | 1080p |
| Botflix Radioo | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2027-01-01T00:39:04Z | 1080p |
| Botflix TV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-01T00:38:35Z | 1080p |
| BR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2027-01-01T00:38:38Z | 1080p |
| BR Fernsehen Süd | `VERIFIED_WORKING` | 5 | 200 | 494 ms | 2027-01-01T00:39:06Z | 1080p |
| BTB Info | `TIMEOUT` | 2 | – | – | 2027-01-01T00:37:00Z | no response within 10s |
| BTB | `INVALID_STREAM` | 3 | 200 | 379 ms | 2027-01-01T00:37:00Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 248 ms | 2027-01-01T00:35:19Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:35:05Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 574 ms | 2027-01-01T00:35:35Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 435 ms | 2027-01-01T00:36:38Z | 720p |
| BX Arts | `UNKNOWN` | 2 | 403 | 15 ms | 2027-01-01T00:39:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| BX Culture | `UNKNOWN` | 2 | 403 | 17 ms | 2027-01-01T00:38:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 709 ms | 2027-01-01T00:37:56Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 36 ms | 2027-01-01T00:36:50Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 15 ms | 2027-01-01T00:39:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2027-01-01T00:34:44Z |  |
| Canal 32 | `VERIFIED_WORKING` | 5 | 200 | 230 ms | 2027-01-01T00:35:46Z | 1080p |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 80 ms | 2027-01-01T00:37:03Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 36 ms | 2027-01-01T00:35:50Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2027-01-01T00:35:35Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:36:50Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 70 ms | 2027-01-01T00:35:29Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:35:21Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 4993 ms | 2027-01-01T00:34:57Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-01T00:37:55Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2027-01-01T00:36:46Z | no response within 10s |
| Canal Once | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2027-01-01T00:38:21Z | 1080p |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 379 ms | 2027-01-01T00:35:38Z | 360p |
| Canal Pulpo TV | `UNKNOWN` | 2 | 403 | 175 ms | 2027-01-01T00:34:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-01T00:34:57Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:36:14Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `UNAVAILABLE` | 2 | 404 | 167 ms | 2027-01-01T00:38:21Z | HTTP 404 (stream not found) |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 172 ms | 2027-01-01T00:37:48Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 12 ms | 2027-01-01T00:38:34Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 40 ms | 2027-01-01T00:37:49Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2027-01-01T00:35:12Z | 600p |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 566 ms | 2027-01-01T00:38:37Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2027-01-01T00:37:45Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2027-01-01T00:38:36Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 493 ms | 2027-01-01T00:35:12Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 324 ms | 2027-01-01T00:35:12Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 470 ms | 2027-01-01T00:35:13Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 68 ms | 2027-01-01T00:35:13Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 340 ms | 2027-01-01T00:35:15Z |  |
| Chamber TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:38:18Z | no response within 10s |
| Channel 7 | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2027-01-01T00:37:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 720 ms | 2027-01-01T00:36:05Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 1057 ms | 2027-01-01T00:35:57Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2027-01-01T00:38:34Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 1326 ms | 2027-01-01T00:37:25Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2027-01-01T00:35:15Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 594 ms | 2027-01-01T00:37:28Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:38:43Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 102 ms | 2027-01-01T00:34:57Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 400 ms | 2027-01-01T00:34:58Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNKNOWN` | 2 | 403 | 28 ms | 2027-01-01T00:37:49Z | HTTP 403 forbidden (could be regional limits or access control) |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 964 ms | 2027-01-01T00:34:51Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 686 ms | 2027-01-01T00:35:54Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2027-01-01T00:35:01Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 27 ms | 2027-01-01T00:38:36Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 238 ms | 2027-01-01T00:39:02Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2027-01-01T00:39:17Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2027-01-01T00:39:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2027-01-01T00:35:38Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 197 ms | 2027-01-01T00:38:34Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 25 ms | 2027-01-01T00:37:49Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `UNKNOWN` | 2 | 403 | 21 ms | 2027-01-01T00:38:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 413 ms | 2027-01-01T00:38:40Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 548 ms | 2027-01-01T00:39:06Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 364 ms | 2027-01-01T00:39:19Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 363 ms | 2027-01-01T00:39:27Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 413 ms | 2027-01-01T00:39:34Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 592 ms | 2027-01-01T00:36:45Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | 503 | 5 ms | 2027-01-01T00:38:01Z | HTTP 503 (server error) |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2027-01-01T00:37:49Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2027-01-01T00:38:57Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 90 ms | 2027-01-01T00:39:14Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:34:47Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| CTB Perth Movies Channel | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:34:48Z | connection error: ConnectError: All connection attempts failed |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2027-01-01T00:34:57Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 609 ms | 2027-01-01T00:34:55Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2027-01-01T00:37:23Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 272 ms | 2027-01-01T00:37:16Z |  |
| Das Erste | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2027-01-01T00:38:05Z | 1080p |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2027-01-01T00:35:25Z | 1080p |
| DBS TV | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-01T00:36:33Z |  |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 44 ms | 2027-01-01T00:37:49Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2027-01-01T00:38:54Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 914 ms | 2027-01-01T00:35:54Z |  |
| Detroit Channel 10 | `UNKNOWN` | 2 | 403 | 68 ms | 2027-01-01T00:37:50Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 21 | `UNKNOWN` | 2 | 403 | 58 ms | 2027-01-01T00:38:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 22 | `UNKNOWN` | 2 | 403 | 25 ms | 2027-01-01T00:39:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 68 | `UNKNOWN` | 2 | 403 | 28 ms | 2027-01-01T00:39:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 683 ms | 2027-01-01T00:34:55Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2027-01-01T00:39:12Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 43 ms | 2027-01-01T00:39:21Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 816 ms | 2027-01-01T00:37:25Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2027-01-01T00:38:53Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 796 ms | 2027-01-01T00:39:17Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2027-01-01T00:39:32Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2027-01-01T00:39:40Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 796 ms | 2027-01-01T00:39:49Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2027-01-01T00:39:57Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2027-01-01T00:40:06Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2027-01-01T00:40:15Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 796 ms | 2027-01-01T00:40:24Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 798 ms | 2027-01-01T00:40:32Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2027-01-01T00:40:40Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 800 ms | 2027-01-01T00:40:49Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 799 ms | 2027-01-01T00:40:57Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2027-01-01T00:41:06Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1001 ms | 2027-01-01T00:35:15Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2027-01-01T00:37:05Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2027-01-01T00:35:01Z | 1080p |
| DR1 | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2027-01-01T00:38:08Z | 1080p |
| DT Play | `UNAVAILABLE` | 2 | 404 | 532 ms | 2027-01-01T00:34:57Z | HTTP 404 (stream not found) |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2027-01-01T00:36:59Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 596 ms | 2027-01-01T00:37:45Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 639 ms | 2027-01-01T00:36:46Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 187 ms | 2027-01-01T00:38:04Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2027-01-01T00:38:04Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2027-01-01T00:38:04Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 712 ms | 2027-01-01T00:36:18Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 1215 ms | 2027-01-01T00:38:45Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 832 ms | 2027-01-01T00:36:19Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2027-01-01T00:38:45Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 690 ms | 2027-01-01T00:39:40Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2027-01-01T00:39:11Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 689 ms | 2027-01-01T00:39:33Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 687 ms | 2027-01-01T00:39:23Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 631 ms | 2027-01-01T00:36:56Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-01T00:37:31Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2027-01-01T00:37:32Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 22 ms | 2027-01-01T00:39:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-01T00:35:30Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2027-01-01T00:35:38Z | 1080p |
| eldo.TV | `VERIFIED_WORKING` | 5 | 200 | 128 ms | 2027-01-01T00:36:36Z |  |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2027-01-01T00:35:23Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2027-01-01T00:38:00Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2027-01-01T00:37:27Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 814 ms | 2027-01-01T00:37:06Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2027-01-01T00:39:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2027-01-01T00:38:09Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2027-01-01T00:39:00Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 617 ms | 2027-01-01T00:38:39Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2027-01-01T00:35:31Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2027-01-01T00:39:07Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2027-01-01T00:39:07Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2027-01-01T00:39:19Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 131 ms | 2027-01-01T00:39:30Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 366 ms | 2027-01-01T00:39:52Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2027-01-01T00:39:57Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 514 ms | 2027-01-01T00:39:41Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2027-01-01T00:38:41Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 319 ms | 2027-01-01T00:39:47Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2027-01-01T00:35:46Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2027-01-01T00:39:36Z | 720p |
| Farra Play | `UNAVAILABLE` | 2 | 404 | 88 ms | 2027-01-01T00:37:03Z | HTTP 404 (stream not found) |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 171 ms | 2027-01-01T00:34:43Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:35:25Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-01T00:37:50Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 79 ms | 2027-01-01T00:38:33Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 434 ms | 2027-01-01T00:38:48Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2027-01-01T00:38:08Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:36:57Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2027-01-01T00:36:48Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2027-01-01T00:37:50Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2027-01-01T00:37:50Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 496 ms | 2027-01-01T00:39:21Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2027-01-01T00:38:10Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2027-01-01T00:39:15Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2027-01-01T00:39:00Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 334 ms | 2027-01-01T00:36:56Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 341 ms | 2027-01-01T00:34:45Z |  |
| Fun Vision | `VERIFIED_WORKING` | 5 | 200 | 677 ms | 2027-01-01T00:37:58Z | 1080p |
| FX 1 | `TIMEOUT` | 2 | – | – | 2027-01-01T00:36:11Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T00:36:11Z |  |
| Galaxy TV | `UNAVAILABLE` | 3 | 200 | 154 ms | 2027-01-01T00:36:49Z | variant playlist: HTTP 404 (stream not found) |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 131 ms | 2027-01-01T00:38:08Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2027-01-01T00:37:50Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2027-01-01T00:39:00Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2027-01-01T00:39:25Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:37:38Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2027-01-01T00:35:38Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2027-01-01T00:37:16Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 562 ms | 2027-01-01T00:37:17Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T00:37:32Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 1154 ms | 2027-01-01T00:35:16Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 695 ms | 2027-01-01T00:35:59Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 768 ms | 2027-01-01T00:35:16Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2027-01-01T00:38:30Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 829 ms | 2027-01-01T00:35:02Z | 1080p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:35:17Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:34:56Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNKNOWN` | 2 | 403 | 13 ms | 2027-01-01T00:38:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| HKTV | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2027-01-01T00:37:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 925 ms | 2027-01-01T00:36:20Z | 352p |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 931 ms | 2027-01-01T00:36:20Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 916 ms | 2027-01-01T00:36:21Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:36:24Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 850 ms | 2027-01-01T00:36:25Z | 720p |
| HLDG-DTV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:36:26Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 884 ms | 2027-01-01T00:36:27Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 1028 ms | 2027-01-01T00:36:27Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1259 ms | 2027-01-01T00:36:27Z |  |
| HOY TV | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2027-01-01T00:38:12Z | HTTP 403 for a stream known or hinted to be region-limited |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2027-01-01T00:36:57Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2027-01-01T00:35:38Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 1030 ms | 2027-01-01T00:35:17Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2027-01-01T00:37:06Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2027-01-01T00:35:22Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 411 ms | 2027-01-01T00:37:39Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1366 ms | 2027-01-01T00:35:59Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2027-01-01T00:35:50Z |  |
| ICONE TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:34:56Z | no response within 10s |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:34:48Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 423 ms | 2027-01-01T00:37:45Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2027-01-01T00:37:33Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 138 ms | 2027-01-01T00:35:50Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2027-01-01T00:37:07Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2027-01-01T00:38:50Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 925 ms | 2027-01-01T00:38:14Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2027-01-01T00:36:00Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2027-01-01T00:35:38Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 452 ms | 2027-01-01T00:37:07Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 635 ms | 2027-01-01T00:35:49Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 379 ms | 2027-01-01T00:37:45Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:39:06Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 655 ms | 2027-01-01T00:37:39Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 462 ms | 2027-01-01T00:37:17Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:39:18Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:39:23Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2027-01-01T00:34:45Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 325 ms | 2027-01-01T00:39:09Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 473 ms | 2027-01-01T00:35:24Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 832 ms | 2027-01-01T00:35:17Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2027-01-01T00:36:51Z |  |
| Jingmen Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 980 ms | 2027-01-01T00:35:17Z |  |
| Jogja TV | `UNAVAILABLE` | 2 | 404 | 1396 ms | 2027-01-01T00:35:55Z | HTTP 404 (stream not found) |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2027-01-01T00:36:13Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 285 ms | 2027-01-01T00:35:21Z | HTTP 404 (stream not found) |
| Kameme TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:36:15Z | no response within 10s |
| Kan 11 | `UNKNOWN` | 2 | 403 | 583 ms | 2027-01-01T00:38:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:34:51Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 419 ms | 2027-01-01T00:38:30Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 452 ms | 2027-01-01T00:36:45Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 519 ms | 2027-01-01T00:37:07Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2027-01-01T00:37:42Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 442 ms | 2027-01-01T00:38:14Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:35:11Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2027-01-01T00:38:06Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 83 ms | 2027-01-01T00:34:58Z |  |
| Kriti TV | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2027-01-01T00:38:11Z | 1080p |
| KTK | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:36:29Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 882 ms | 2027-01-01T00:36:28Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2027-01-01T00:37:42Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 87 ms | 2027-01-01T00:37:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 986 ms | 2027-01-01T00:38:09Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 16 ms | 2027-01-01T00:39:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2027-01-01T00:39:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2027-01-01T00:39:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 11 ms | 2027-01-01T00:39:35Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 9 ms | 2027-01-01T00:35:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 12 ms | 2027-01-01T00:38:40Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 37 ms | 2027-01-01T00:38:09Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 208 ms | 2027-01-01T00:36:57Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 141 ms | 2027-01-01T00:38:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 168 ms | 2027-01-01T00:37:50Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 1047 ms | 2027-01-01T00:37:56Z | 1080p |
| Larivision TV | `INVALID_STREAM` | 4 | 200 | 79 ms | 2027-01-01T00:35:30Z | segment bytes are not a recognised media container |
| Laura Dave Media TV | `VERIFIED_WORKING` | 5 | 200 | 629 ms | 2027-01-01T00:35:11Z | 720p |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 17 ms | 2027-01-01T00:37:51Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `VERIFIED_WORKING` | 5 | 200 | 19 ms | 2027-01-01T00:35:46Z | 720p |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:37:24Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2027-01-01T00:35:51Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2027-01-01T00:35:05Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 200 ms | 2027-01-01T00:37:51Z | HTTP 404 (stream not found) |
| LIVExLIVE | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2027-01-01T00:37:51Z | 1080p |
| Love TV | `UNAVAILABLE` | 2 | 404 | 318 ms | 2027-01-01T00:39:19Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2027-01-01T00:36:35Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 136 ms | 2027-01-01T00:38:46Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2027-01-01T00:39:09Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2027-01-01T00:39:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2027-01-01T00:39:24Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:36:36Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2027-01-01T00:38:19Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 163 ms | 2027-01-01T00:35:31Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2027-01-01T00:36:37Z | 720p |
| M-Net HD | `UNAVAILABLE` | 2 | 500 | 341 ms | 2027-01-01T00:36:45Z | HTTP 500 (server error) |
| M-Net Info | `UNAVAILABLE` | 2 | 500 | 353 ms | 2027-01-01T00:38:49Z | HTTP 500 (server error) |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 284 ms | 2027-01-01T00:36:45Z | unexpected content type text/html |
| M-Net Sport | `UNAVAILABLE` | 2 | 500 | 341 ms | 2027-01-01T00:39:10Z | HTTP 500 (server error) |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2027-01-01T00:36:48Z |  |
| Madaniyat | `VERIFIED_WORKING` | 5 | 200 | 576 ms | 2027-01-01T00:38:44Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 27 ms | 2027-01-01T00:35:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 51 ms | 2027-01-01T00:35:25Z | HTTP 403 forbidden (could be regional limits or access control) |
| Master Chefs Academy TV | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2027-01-01T00:37:46Z |  |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 878 ms | 2027-01-01T00:34:51Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 83 ms | 2027-01-01T00:37:55Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 185 ms | 2027-01-01T00:34:59Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2027-01-01T00:37:25Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 274 ms | 2027-01-01T00:38:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 278 ms | 2027-01-01T00:38:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 296 ms | 2027-01-01T00:38:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 73 ms | 2027-01-01T00:34:45Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2027-01-01T00:36:11Z |  |
| Metaleitor TV | `UNKNOWN` | 2 | 403 | 110 ms | 2027-01-01T00:38:36Z | HTTP 403 forbidden (could be regional limits or access control) |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 757 ms | 2027-01-01T00:35:04Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2027-01-01T00:36:57Z |  |
| Mir Belogorya | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2027-01-01T00:37:17Z | 1080p |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 988 ms | 2027-01-01T00:36:46Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 1222 ms | 2027-01-01T00:38:50Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 685 ms | 2027-01-01T00:39:13Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 896 ms | 2027-01-01T00:39:26Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2027-01-01T00:37:34Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2027-01-01T00:36:39Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2027-01-01T00:38:46Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 800 ms | 2027-01-01T00:36:39Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2027-01-01T00:35:21Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2027-01-01T00:36:38Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2027-01-01T00:35:54Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 521 ms | 2027-01-01T00:37:28Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 826 ms | 2027-01-01T00:36:19Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2027-01-01T00:37:51Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 250 ms | 2027-01-01T00:35:49Z | 1080p |
| Nanduti | `VERIFIED_WORKING` | 5 | 200 | 215 ms | 2027-01-01T00:37:04Z |  |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 283 ms | 2027-01-01T00:37:17Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2027-01-01T00:35:43Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2027-01-01T00:39:24Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2027-01-01T00:37:07Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 197 ms | 2027-01-01T00:37:52Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 95 ms | 2027-01-01T00:38:57Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2027-01-01T00:39:14Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2027-01-01T00:37:52Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2027-01-01T00:35:43Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2027-01-01T00:35:26Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2027-01-01T00:38:39Z | 1080p |
| NDR Fernsehen Niedersachsen | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2027-01-01T00:39:06Z | 1080p |
| NDR Fernsehen Schleswig-Holstein | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2027-01-01T00:39:19Z | 1080p |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2027-01-01T00:38:12Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2027-01-01T00:38:13Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 801 ms | 2027-01-01T00:38:38Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2027-01-01T00:35:18Z |  |
| Nevskiy | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2027-01-01T00:39:13Z | 720p |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2027-01-01T00:34:44Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 1165 ms | 2027-01-01T00:36:49Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2027-01-01T00:38:16Z | 720p |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 743 ms | 2027-01-01T00:35:43Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2027-01-01T00:38:08Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2027-01-01T00:34:57Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2027-01-01T00:37:10Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 25 ms | 2027-01-01T00:38:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 650 ms | 2027-01-01T00:35:27Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 366 ms | 2027-01-01T00:37:52Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2027-01-01T00:38:58Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2027-01-01T00:39:16Z |  |
| NTK TV | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2027-01-01T00:37:42Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 19 ms | 2027-01-01T00:37:25Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 18 ms | 2027-01-01T00:39:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 17 ms | 2027-01-01T00:38:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 30 ms | 2027-01-01T00:39:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2027-01-01T00:35:38Z | 1080p |
| Oireachtas TV | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2027-01-01T00:35:56Z | 720p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2027-01-01T00:35:39Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 1105 ms | 2027-01-01T00:35:27Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 408 ms | 2027-01-01T00:35:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 400 ms | 2027-01-01T00:38:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 338 ms | 2027-01-01T00:36:01Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 145 ms | 2027-01-01T00:36:58Z | 1080p |
| ONE | `GEO_RESTRICTED` | 2 | 403 | 303 ms | 2027-01-01T00:38:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 221 ms | 2027-01-01T00:39:21Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 922 ms | 2027-01-01T00:37:39Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 598 ms | 2027-01-01T00:34:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 546 ms | 2027-01-01T00:34:42Z |  |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 955 ms | 2027-01-01T00:34:42Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-01T00:35:05Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 1199 ms | 2027-01-01T00:36:28Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2027-01-01T00:36:11Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 615 ms | 2027-01-01T00:36:32Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 882 ms | 2027-01-01T00:35:47Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2027-01-01T00:37:52Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 99 ms | 2027-01-01T00:35:02Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 449 ms | 2027-01-01T00:37:04Z |  |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2027-01-01T00:38:38Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2027-01-01T00:35:56Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-01T00:39:22Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2027-01-01T00:39:30Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 54 ms | 2027-01-01T00:38:59Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2027-01-01T00:39:15Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 57 ms | 2027-01-01T00:37:53Z | 720p |
| PBS | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-01T00:37:53Z | 1080p |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 689 ms | 2027-01-01T00:36:14Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-01T00:38:44Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-01T00:39:09Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2027-01-01T00:37:40Z | no response within 10s |
| Perviy otdel | `VERIFIED_WORKING` | 5 | 200 | 423 ms | 2027-01-01T00:39:24Z | 720p |
| Pes | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2027-01-01T00:39:33Z | 720p |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 298 ms | 2027-01-01T00:38:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-01T00:39:27Z | 480p |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2027-01-01T00:34:42Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 821 ms | 2027-01-01T00:35:24Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 1583 ms | 2027-01-01T00:37:34Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 1436 ms | 2027-01-01T00:38:53Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 861 ms | 2027-01-01T00:39:15Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 864 ms | 2027-01-01T00:39:26Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 859 ms | 2027-01-01T00:39:34Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 865 ms | 2027-01-01T00:39:42Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 858 ms | 2027-01-01T00:39:48Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-01T00:36:15Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2027-01-01T00:36:01Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 465 ms | 2027-01-01T00:36:40Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:36:42Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 411 ms | 2027-01-01T00:38:23Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 394 ms | 2027-01-01T00:39:02Z | 1080p |
| Qatar Television The Holy Quran | `UNAVAILABLE` | 2 | 404 | 531 ms | 2027-01-01T00:39:17Z | HTTP 404 (stream not found) |
| Qmusic | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2027-01-01T00:36:51Z | 720p |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2027-01-01T00:36:30Z | no response within 10s |
| QPVN | `UNAVAILABLE` | 3 | 200 | 800 ms | 2027-01-01T00:37:56Z | variant playlist: HTTP 404 (stream not found) |
| QTV Gambia | `VERIFIED_WORKING` | 5 | 200 | 942 ms | 2027-01-01T00:35:48Z |  |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2027-01-01T00:37:24Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 11 ms | 2027-01-01T00:39:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2027-01-01T00:36:52Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2027-01-01T00:35:51Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2027-01-01T00:36:14Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 411 ms | 2027-01-01T00:35:06Z | 1080p |
| Radio Ticino Channel | `VERIFIED_WORKING` | 5 | 200 | 331 ms | 2027-01-01T00:35:05Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 531 ms | 2027-01-01T00:36:53Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 850 ms | 2027-01-01T00:37:01Z | 1080p |
| Radyo Gunes | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2027-01-01T00:37:34Z |  |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 146 ms | 2027-01-01T00:39:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 183 ms | 2027-01-01T00:39:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 212 ms | 2027-01-01T00:36:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 168 ms | 2027-01-01T00:36:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 171 ms | 2027-01-01T00:39:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 220 ms | 2027-01-01T00:38:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 173 ms | 2027-01-01T00:39:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 18 ms | 2027-01-01T00:38:15Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 167 ms | 2027-01-01T00:39:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 188 ms | 2027-01-01T00:39:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 240 ms | 2027-01-01T00:39:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 174 ms | 2027-01-01T00:39:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 153 ms | 2027-01-01T00:39:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:35:54Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2027-01-01T00:37:53Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 268 ms | 2027-01-01T00:38:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 274 ms | 2027-01-01T00:38:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `VERIFIED_WORKING` | 5 | 200 | 565 ms | 2027-01-01T00:37:17Z | 576p |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 230 ms | 2027-01-01T00:37:54Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2027-01-01T00:37:08Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 120 ms | 2027-01-01T00:34:42Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 911 ms | 2027-01-01T00:38:06Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 1104 ms | 2027-01-01T00:35:48Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 15 ms | 2027-01-01T00:39:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 333 ms | 2027-01-01T00:39:33Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 813 ms | 2027-01-01T00:38:11Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 122 ms | 2027-01-01T00:38:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2027-01-01T00:36:37Z | 1080p |
| RTL Tele Letzebuerg | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2027-01-01T00:36:37Z | 1080p |
| RTL Web Radio TV | `VERIFIED_WORKING` | 5 | 200 | 138 ms | 2027-01-01T00:36:37Z | 1080p |
| RTL Zwee | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2027-01-01T00:38:47Z | 1080p |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2027-01-01T00:34:52Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2027-01-01T00:34:52Z | 480p |
| RTRS plus | `VERIFIED_WORKING` | 5 | 200 | 698 ms | 2027-01-01T00:34:50Z | 720p |
| RTRS TV | `UNAVAILABLE` | 2 | 404 | 321 ms | 2027-01-01T00:34:50Z | HTTP 404 (stream not found) |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2027-01-01T00:36:53Z | 1080p |
| RTV Noord | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2027-01-01T00:38:21Z | 1080p |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2027-01-01T00:37:11Z |  |
| RTV Utrecht | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2027-01-01T00:38:21Z | 1080p |
| RTV Zenica | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2027-01-01T00:34:50Z |  |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 678 ms | 2027-01-01T00:37:18Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 357 ms | 2027-01-01T00:36:06Z | 1080p |
| S1 | `VERIFIED_WORKING` | 5 | 200 | 562 ms | 2027-01-01T00:38:52Z |  |
| S4C | `GEO_RESTRICTED` | 2 | 403 | 61 ms | 2027-01-01T00:38:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 859 ms | 2027-01-01T00:35:55Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2027-01-01T00:37:19Z | 1080p |
| Samarra TV | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2027-01-01T00:36:06Z | 576p |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 1107 ms | 2027-01-01T00:38:12Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 885 ms | 2027-01-01T00:39:01Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 226 ms | 2027-01-01T00:35:03Z |  |
| Señal Colombia | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2027-01-01T00:38:02Z |  |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2027-01-01T00:38:16Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2027-01-01T00:37:08Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 375 ms | 2027-01-01T00:34:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 119 ms | 2027-01-01T00:37:55Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:34:42Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2027-01-01T00:36:06Z | 1080p |
| Shandong TV Life Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:35:18Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shandong TV Qilu Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:38:37Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 633 ms | 2027-01-01T00:37:19Z | 1080p |
| Shef | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-01T00:39:40Z | 720p |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 400 ms | 2027-01-01T00:35:52Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2027-01-01T00:34:49Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 668 ms | 2027-01-01T00:35:22Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 901 ms | 2027-01-01T00:37:40Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 984 ms | 2027-01-01T00:38:37Z |  |
| Skoraya pomoshch | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2027-01-01T00:39:45Z | 720p |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 43 ms | 2027-01-01T00:34:42Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2027-01-01T00:34:42Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2027-01-01T00:37:37Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 751 ms | 2027-01-01T00:36:12Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2027-01-01T00:35:07Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 337 ms | 2027-01-01T00:35:49Z |  |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 215 ms | 2027-01-01T00:39:30Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:37:35Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNKNOWN` | 2 | 403 | 16 ms | 2027-01-01T00:38:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2027-01-01T00:38:11Z |  |
| Stingray Classica | `VERIFIED_WORKING` | 5 | 200 | 73 ms | 2027-01-01T00:35:03Z | 1080p |
| Stingray DJAZZ | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2027-01-01T00:38:36Z | 1080p |
| Stingray Everything '80s | `VERIFIED_WORKING` | 5 | 200 | 63 ms | 2027-01-01T00:39:04Z | 1080p |
| Stingray Hit List | `VERIFIED_WORKING` | 5 | 200 | 64 ms | 2027-01-01T00:39:18Z | 1080p |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2027-01-01T00:39:25Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 60 ms | 2027-01-01T00:39:33Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 54 ms | 2027-01-01T00:39:37Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 49 ms | 2027-01-01T00:39:40Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2027-01-01T00:39:43Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 71 ms | 2027-01-01T00:39:46Z | 1080p |
| Stingray The Spa | `VERIFIED_WORKING` | 5 | 200 | 65 ms | 2027-01-01T00:39:49Z | 1080p |
| Stingray Today's K-Pop | `VERIFIED_WORKING` | 5 | 200 | 64 ms | 2027-01-01T00:39:52Z | 1080p |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1377 ms | 2027-01-01T00:37:26Z | 1080p |
| Streekstad Central | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2027-01-01T00:36:53Z |  |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2027-01-01T00:39:05Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2027-01-01T00:38:36Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2027-01-01T00:38:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2027-01-01T00:39:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2027-01-01T00:39:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2027-01-01T00:34:47Z | 1080p |
| Swamiji TV Australian | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2027-01-01T00:38:36Z | 1080p |
| Swamiji TV European | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2027-01-01T00:39:05Z | 1080p |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 271 ms | 2027-01-01T00:38:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 279 ms | 2027-01-01T00:38:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 16 ms | 2027-01-01T00:39:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 585 ms | 2027-01-01T00:34:45Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2027-01-01T00:38:04Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2027-01-01T00:36:35Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2027-01-01T00:37:56Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 37 ms | 2027-01-01T00:38:42Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2027-01-01T00:39:08Z | 720p |
| TBCN | `UNKNOWN` | 2 | 403 | 17 ms | 2027-01-01T00:37:55Z | HTTP 403 forbidden (could be regional limits or access control) |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 1390 ms | 2027-01-01T00:36:28Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2027-01-01T00:37:11Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2027-01-01T00:38:50Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2027-01-01T00:40:04Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2027-01-01T00:39:20Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2027-01-01T00:39:42Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2027-01-01T00:35:40Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2027-01-01T00:37:09Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 664 ms | 2027-01-01T00:37:10Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 49 ms | 2027-01-01T00:35:51Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2027-01-01T00:39:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:35:47Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2027-01-01T00:37:40Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:36:58Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 22 ms | 2027-01-01T00:38:09Z | HTTP 400 |
| TeleMia Extra | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2027-01-01T00:38:44Z |  |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2027-01-01T00:36:15Z |  |
| Telemotril | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2027-01-01T00:35:41Z | 1080p |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 911 ms | 2027-01-01T00:36:15Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2027-01-01T00:37:55Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2027-01-01T00:34:50Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2027-01-01T00:37:01Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2027-01-01T00:37:10Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2027-01-01T00:36:42Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:36:15Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 413 ms | 2027-01-01T00:37:35Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 928 ms | 2027-01-01T00:37:57Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 1083 ms | 2027-01-01T00:37:27Z | 1080p |
| The Indie Beat Television | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2027-01-01T00:37:55Z | 720p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-01T00:39:02Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 649 ms | 2027-01-01T00:36:02Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 783 ms | 2027-01-01T00:35:54Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 465 ms | 2027-01-01T00:35:42Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 298 ms | 2027-01-01T00:38:53Z | HTTP 401 (authentication required) |
| TJK TV | `UNAVAILABLE` | 2 | 404 | 809 ms | 2027-01-01T00:37:36Z | HTTP 404 (stream not found) |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 184 ms | 2027-01-01T00:35:49Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2027-01-01T00:38:46Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 128 ms | 2027-01-01T00:39:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 597 ms | 2027-01-01T00:37:27Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2027-01-01T00:36:46Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 755 ms | 2027-01-01T00:38:44Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 723 ms | 2027-01-01T00:36:58Z | 1080p |
| TRT 1 | `VERIFIED_WORKING` | 5 | 200 | 186 ms | 2027-01-01T00:38:28Z | 1440p |
| TRT 2 | `UNKNOWN` | 2 | 403 | 14 ms | 2027-01-01T00:38:31Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Arabi | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2027-01-01T00:38:29Z | 1440p |
| TRT Avaz | `UNAVAILABLE` | 4 | 200 | 72 ms | 2027-01-01T00:38:31Z | segment: HTTP 404 (stream not found) |
| TRT Belgesel | `UNKNOWN` | 2 | 403 | 30 ms | 2027-01-01T00:38:28Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 258 ms | 2027-01-01T00:38:28Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 1046 ms | 2027-01-01T00:38:30Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 660 ms | 2027-01-01T00:38:31Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2027-01-01T00:38:31Z | 720p |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2027-01-01T00:38:28Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2027-01-01T00:38:32Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 135 ms | 2027-01-01T00:38:29Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 17 ms | 2027-01-01T00:38:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 1085 ms | 2027-01-01T00:38:32Z | 1440p |
| TRT World | `VERIFIED_WORKING` | 5 | 200 | 146 ms | 2027-01-01T00:38:28Z | 1440p |
| TSV | `UNKNOWN` | 2 | 403 | 423 ms | 2027-01-01T00:36:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2027-01-01T00:37:37Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2027-01-01T00:35:29Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 686 ms | 2027-01-01T00:37:58Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 29 ms | 2027-01-01T00:36:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2027-01-01T00:35:00Z | no response within 10s |
| TV Câmara | `VERIFIED_WORKING` | 5 | 200 | 588 ms | 2027-01-01T00:37:58Z | 1080p |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2027-01-01T00:35:31Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 615 ms | 2027-01-01T00:35:00Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 438 ms | 2027-01-01T00:37:37Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-01T00:37:12Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2027-01-01T00:35:31Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2027-01-01T00:37:23Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 661 ms | 2027-01-01T00:36:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2027-01-01T00:37:12Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2027-01-01T00:37:21Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 161 ms | 2027-01-01T00:36:54Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 438 ms | 2027-01-01T00:35:10Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2027-01-01T00:34:51Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 755 ms | 2027-01-01T00:37:58Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:34:45Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2027-01-01T00:37:21Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2027-01-01T00:38:15Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 36 ms | 2027-01-01T00:38:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 22 ms | 2027-01-01T00:35:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 22 ms | 2027-01-01T00:38:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 28 ms | 2027-01-01T00:39:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2027-01-01T00:39:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 27 ms | 2027-01-01T00:39:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 560 ms | 2027-01-01T00:39:27Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 519 ms | 2027-01-01T00:37:41Z | HTTP 404 (stream not found) |
| TVC Benin | `UNKNOWN` | 2 | 403 | 39 ms | 2027-01-01T00:34:57Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 306 ms | 2027-01-01T00:38:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 303 ms | 2027-01-01T00:39:01Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 300 ms | 2027-01-01T00:39:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2027-01-01T00:38:20Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 16 ms | 2027-01-01T00:38:40Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 372 ms | 2027-01-01T00:39:05Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 804 ms | 2027-01-01T00:39:32Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 372 ms | 2027-01-01T00:39:18Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 756 ms | 2027-01-01T00:38:00Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2027-01-01T00:39:23Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2027-01-01T00:37:01Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 379 ms | 2027-01-01T00:37:02Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 1263 ms | 2027-01-01T00:35:55Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2027-01-01T00:35:00Z |  |
| TVM Internacional | `VERIFIED_WORKING` | 5 | 200 | 1142 ms | 2027-01-01T00:38:50Z |  |
| TVM | `AUTH_REQUIRED` | 2 | 401 | 379 ms | 2027-01-01T00:36:47Z | HTTP 401 (authentication required) |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 814 ms | 2027-01-01T00:36:48Z |  |
| TVMnews+ | `UNKNOWN` | 2 | 403 | 321 ms | 2027-01-01T00:36:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVMsport+ | `UNKNOWN` | 2 | 403 | 359 ms | 2027-01-01T00:38:49Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2027-01-01T00:38:40Z | 1440p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2027-01-01T00:38:24Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2027-01-01T00:38:25Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 260 ms | 2027-01-01T00:38:25Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2027-01-01T00:38:25Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T00:38:27Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 192 ms | 2027-01-01T00:38:25Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2027-01-01T00:38:25Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2027-01-01T00:38:20Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2027-01-01T00:38:27Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2027-01-01T00:38:27Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 608 ms | 2027-01-01T00:38:12Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2027-01-01T00:39:00Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 212 ms | 2027-01-01T00:36:54Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 516 ms | 2027-01-01T00:38:50Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 403 ms | 2027-01-01T00:39:12Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `INVALID_STREAM` | 3 | 200 | 602 ms | 2027-01-01T00:39:20Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 353 ms | 2027-01-01T00:39:25Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 484 ms | 2027-01-01T00:39:33Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 418 ms | 2027-01-01T00:39:36Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 391 ms | 2027-01-01T00:39:38Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 428 ms | 2027-01-01T00:39:40Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2027-01-01T00:36:54Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 404 ms | 2027-01-01T00:39:43Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `INVALID_STREAM` | 3 | 200 | 707 ms | 2027-01-01T00:39:46Z | manifest: body does not start with #EXTM3U |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T00:35:10Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 803 ms | 2027-01-01T00:36:32Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 60 ms | 2027-01-01T00:36:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 366 ms | 2027-01-01T00:38:16Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:36:48Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 1179 ms | 2027-01-01T00:37:21Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2027-01-01T00:36:44Z | 1080p |
| UTRK | `VERIFIED_WORKING` | 5 | 200 | 577 ms | 2027-01-01T00:39:11Z |  |
| UTV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:35:31Z | connection error: ConnectError: All connection attempts failed |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2027-01-01T00:35:32Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 343 ms | 2027-01-01T00:38:39Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 347 ms | 2027-01-01T00:39:07Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2027-01-01T00:39:20Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2027-01-01T00:35:42Z |  |
| VH010 Robot Music Television | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2027-01-01T00:39:19Z | 540p |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 509 ms | 2027-01-01T00:36:38Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 917 ms | 2027-01-01T00:36:14Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 619 ms | 2027-01-01T00:36:02Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:37:21Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 223 ms | 2027-01-01T00:36:44Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 673 ms | 2027-01-01T00:38:11Z | 720p |
| VSCTV | `UNKNOWN` | 2 | 403 | 14 ms | 2027-01-01T00:37:55Z | HTTP 403 forbidden (could be regional limits or access control) |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 557 ms | 2027-01-01T00:36:56Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2027-01-01T00:35:10Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 820 ms | 2027-01-01T00:36:02Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2027-01-01T00:37:55Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2027-01-01T00:38:07Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:37:55Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 52 ms | 2027-01-01T00:39:12Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 57 ms | 2027-01-01T00:39:21Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2027-01-01T00:38:54Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2027-01-01T00:39:30Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 44 ms | 2027-01-01T00:38:33Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 353 ms | 2027-01-01T00:37:55Z | unsafe URL in manifest: port 3594 not allowed |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 252 ms | 2027-01-01T00:34:44Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2027-01-01T00:39:13Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 31 ms | 2027-01-01T00:38:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 164 ms | 2027-01-01T00:39:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2027-01-01T00:35:29Z | 720p |
| YourTime TV | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2027-01-01T00:36:12Z | 1080p |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2027-01-01T00:39:35Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2027-01-01T00:39:39Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2027-01-01T00:37:41Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-01T00:37:37Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 938 ms | 2027-01-01T00:36:03Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 967 ms | 2027-01-01T00:38:43Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 950 ms | 2027-01-01T00:39:10Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 270 ms | 2027-01-01T00:38:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `GEO_RESTRICTED` | 2 | 403 | 300 ms | 2027-01-01T00:38:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 332 ms | 2027-01-01T00:38:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `VERIFIED_WORKING` | 5 | 200 | 30 ms | 2027-01-01T00:39:56Z | 1080p |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 450 ms | 2027-01-01T00:36:55Z | HTTP 404 (stream not found) |
| ZikaTV | `VERIFIED_WORKING` | 5 | 200 | 526 ms | 2027-01-01T00:35:47Z |  |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 936 ms | 2027-01-01T00:39:23Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 389 ms | 2027-01-01T00:36:46Z |  |

## Changes since the previous run

Compared with the run at 2026-12-31T18:54:05Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 3 |
| Newly quarantined | 4 |
| Restored (verified again after quarantine) | 0 |
| Removed from publication | 0 |

Published 688 · verified playlist 610 · quarantined 156 · pending authorization 0 · integrity OK. Details: `reports/changes.md`.

Tiers: official 688 (610 verified) · community 5505 verified / 1195 untested · free VOD 15248 items.

**Needs attention:**

- 4 channel(s) newly quarantined (failing repeatedly)
