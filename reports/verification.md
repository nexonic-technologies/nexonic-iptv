# Verification report

- Run: `run-20270102T102254Z`
- Started: 2027-01-02T10:22:54Z (UTC) · Finished: 2027-01-02T10:32:17Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 873

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 3 |
| `GEO_RESTRICTED` | 70 |
| `INVALID_STREAM` | 16 |
| `TIMEOUT` | 30 |
| `UNAVAILABLE` | 99 |
| `UNKNOWN` | 55 |
| `VERIFIED_WORKING` | 600 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:25:38Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 70 ms | 2027-01-02T10:24:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 38 ms | 2027-01-02T10:23:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 47 ms | 2027-01-02T10:27:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 341 ms | 2027-01-02T10:24:24Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 711 ms | 2027-01-02T10:23:46Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 373 ms | 2027-01-02T10:25:50Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 577 ms | 2027-01-02T10:26:19Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 571 ms | 2027-01-02T10:27:36Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 623 ms | 2027-01-02T10:27:57Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 537 ms | 2027-01-02T10:28:04Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 588 ms | 2027-01-02T10:28:11Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-02T10:28:20Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2027-01-02T10:28:24Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 128 ms | 2027-01-02T10:28:29Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2027-01-02T10:28:34Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2027-01-02T10:28:39Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 319 ms | 2027-01-02T10:26:43Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 88 ms | 2027-01-02T10:26:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 101 ms | 2027-01-02T10:27:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 84 ms | 2027-01-02T10:28:10Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 576 ms | 2027-01-02T10:26:43Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2027-01-02T10:27:40Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 282 ms | 2027-01-02T10:26:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2027-01-02T10:23:57Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 448 ms | 2027-01-02T10:23:58Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2027-01-02T10:25:57Z |  |
| 5 minut tishiny | `VERIFIED_WORKING` | 5 | 200 | 940 ms | 2027-01-02T10:25:39Z | 720p |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2027-01-02T10:23:18Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 960 ms | 2027-01-02T10:25:40Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 37 ms | 2027-01-02T10:23:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2027-01-02T10:25:12Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:22:54Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2027-01-02T10:24:12Z |  |
| Abai TV | `VERIFIED_WORKING` | 5 | 200 | 598 ms | 2027-01-02T10:26:53Z | 1080p |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2027-01-02T10:22:54Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 157 ms | 2027-01-02T10:27:13Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 960 ms | 2027-01-02T10:24:36Z |  |
| ACN TV | `INVALID_STREAM` | 4 | 200 | 96 ms | 2027-01-02T10:23:24Z | segment bytes are not a recognised media container |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 259 ms | 2027-01-02T10:26:14Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:24:18Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2027-01-02T10:26:14Z |  |
| Afontovo | `TIMEOUT` | 2 | – | – | 2027-01-02T10:25:40Z | no response within 10s |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2027-01-02T10:28:41Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2027-01-02T10:28:45Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 553 ms | 2027-01-02T10:24:59Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2027-01-02T10:23:58Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2027-01-02T10:22:54Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2027-01-02T10:27:43Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2027-01-02T10:27:59Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2027-01-02T10:27:14Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2027-01-02T10:26:57Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2027-01-02T10:26:57Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 291 ms | 2027-01-02T10:26:59Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2027-01-02T10:25:26Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 309 ms | 2027-01-02T10:24:13Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2027-01-02T10:24:19Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2027-01-02T10:22:54Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2027-01-02T10:23:46Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:27:30Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 688 ms | 2027-01-02T10:22:56Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:26:50Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `VERIFIED_WORKING` | 5 | 200 | 183 ms | 2027-01-02T10:25:19Z | 720p |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 1002 ms | 2027-01-02T10:26:15Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2027-01-02T10:23:58Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 663 ms | 2027-01-02T10:25:40Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 688 ms | 2027-01-02T10:27:31Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 551 ms | 2027-01-02T10:27:54Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2027-01-02T10:28:07Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2027-01-02T10:28:17Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 548 ms | 2027-01-02T10:28:26Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 657 ms | 2027-01-02T10:28:37Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 583 ms | 2027-01-02T10:29:00Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2027-01-02T10:29:07Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 1376 ms | 2027-01-02T10:29:17Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2027-01-02T10:29:27Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2027-01-02T10:29:35Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 1381 ms | 2027-01-02T10:29:43Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 596 ms | 2027-01-02T10:29:50Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 624 ms | 2027-01-02T10:30:02Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 594 ms | 2027-01-02T10:30:13Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 582 ms | 2027-01-02T10:30:20Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 1526 ms | 2027-01-02T10:30:29Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 586 ms | 2027-01-02T10:30:38Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 579 ms | 2027-01-02T10:30:55Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 839 ms | 2027-01-02T10:30:46Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 836 ms | 2027-01-02T10:31:03Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 595 ms | 2027-01-02T10:31:11Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 594 ms | 2027-01-02T10:31:20Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 608 ms | 2027-01-02T10:31:29Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 1036 ms | 2027-01-02T10:31:43Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 870 ms | 2027-01-02T10:31:50Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 636 ms | 2027-01-02T10:31:58Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 626 ms | 2027-01-02T10:32:07Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 615 ms | 2027-01-02T10:32:17Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:24:34Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:26:43Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2027-01-02T10:23:37Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 733 ms | 2027-01-02T10:24:35Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2027-01-02T10:26:52Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 407 ms | 2027-01-02T10:26:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 319 ms | 2027-01-02T10:27:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:25:52Z | no response within 10s |
| Asharq News | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2027-01-02T10:25:50Z | 1080p |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:24:54Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 681 ms | 2027-01-02T10:25:41Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 729 ms | 2027-01-02T10:27:31Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2027-01-02T10:26:08Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2027-01-02T10:23:47Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2027-01-02T10:26:20Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 192 ms | 2027-01-02T10:25:23Z | 480p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 844 ms | 2027-01-02T10:27:00Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 855 ms | 2027-01-02T10:27:42Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:24:07Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2027-01-02T10:27:22Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 45 ms | 2027-01-02T10:23:32Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2027-01-02T10:24:24Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2027-01-02T10:24:26Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2027-01-02T10:26:20Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 192 ms | 2027-01-02T10:23:14Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 1102 ms | 2027-01-02T10:23:25Z |  |
| Bailen TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:23:47Z | no response within 10s |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2027-01-02T10:23:00Z | 1080p |
| Balabol | `VERIFIED_WORKING` | 5 | 200 | 965 ms | 2027-01-02T10:27:30Z | 720p |
| Balapan | `VERIFIED_WORKING` | 5 | 200 | 574 ms | 2027-01-02T10:26:54Z | 1080p |
| Balastan | `VERIFIED_WORKING` | 5 | 200 | 947 ms | 2027-01-02T10:24:32Z |  |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 494 ms | 2027-01-02T10:23:02Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2027-01-02T10:25:29Z |  |
| BATV Government TV | `UNKNOWN` | 2 | 403 | 37 ms | 2027-01-02T10:27:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| BATV | `UNKNOWN` | 2 | 403 | 38 ms | 2027-01-02T10:26:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2027-01-02T10:26:14Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 401 ms | 2027-01-02T10:25:12Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 780 ms | 2027-01-02T10:23:06Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 967 ms | 2027-01-02T10:25:23Z | 450p |
| BIG Civic Channel | `UNKNOWN` | 2 | 403 | 73 ms | 2027-01-02T10:26:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 630 ms | 2027-01-02T10:26:28Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 965 ms | 2027-01-02T10:27:39Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `INVALID_STREAM` | 3 | 200 | 225 ms | 2027-01-02T10:24:10Z | unexpected content type text/html |
| Biznet Kids | `INVALID_STREAM` | 3 | 200 | 185 ms | 2027-01-02T10:27:20Z | unexpected content type text/html |
| Biznet Lifestyle | `INVALID_STREAM` | 3 | 200 | 208 ms | 2027-01-02T10:27:46Z | unexpected content type text/html |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 214 ms | 2027-01-02T10:26:08Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2027-01-02T10:26:20Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2027-01-02T10:27:11Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1286 ms | 2027-01-02T10:26:30Z |  |
| Bonce TV | `UNAVAILABLE` | 2 | 404 | 71 ms | 2027-01-02T10:23:35Z | HTTP 404 (stream not found) |
| Botflix Kids | `VERIFIED_WORKING` | 5 | 200 | 383 ms | 2027-01-02T10:28:23Z | 480p |
| Botflix News Network | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-02T10:28:18Z | 480p |
| Botflix Radioo | `VERIFIED_WORKING` | 5 | 200 | 364 ms | 2027-01-02T10:27:45Z | 1080p |
| Botflix TV | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2027-01-02T10:27:14Z | 1080p |
| BR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 327 ms | 2027-01-02T10:27:16Z | 1080p |
| BR Fernsehen Süd | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2027-01-02T10:27:48Z | 1080p |
| BTB Info | `TIMEOUT` | 2 | – | – | 2027-01-02T10:25:24Z | no response within 10s |
| BTB | `INVALID_STREAM` | 3 | 200 | 503 ms | 2027-01-02T10:25:24Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 181 ms | 2027-01-02T10:23:32Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:23:18Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 566 ms | 2027-01-02T10:23:48Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 491 ms | 2027-01-02T10:24:59Z | 720p |
| BX Arts | `UNKNOWN` | 2 | 403 | 36 ms | 2027-01-02T10:27:42Z | HTTP 403 forbidden (could be regional limits or access control) |
| BX Culture | `UNKNOWN` | 2 | 403 | 43 ms | 2027-01-02T10:27:11Z | HTTP 403 forbidden (could be regional limits or access control) |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 828 ms | 2027-01-02T10:26:29Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 55 ms | 2027-01-02T10:25:12Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 45 ms | 2027-01-02T10:28:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 599 ms | 2027-01-02T10:22:56Z |  |
| Canal 32 | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T10:24:00Z | 1080p |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 184 ms | 2027-01-02T10:25:27Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 162 ms | 2027-01-02T10:24:05Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 929 ms | 2027-01-02T10:23:48Z |  |
| Canal Cvision | `INVALID_STREAM` | 3 | 200 | 258 ms | 2027-01-02T10:25:12Z | unexpected content type text/html |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 162 ms | 2027-01-02T10:23:42Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:23:34Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 681 ms | 2027-01-02T10:23:11Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2027-01-02T10:26:28Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2027-01-02T10:25:08Z | no response within 10s |
| Canal Once | `VERIFIED_WORKING` | 5 | 200 | 69 ms | 2027-01-02T10:26:56Z | 1080p |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2027-01-02T10:23:51Z | 360p |
| Canal Pulpo TV | `VERIFIED_WORKING` | 5 | 200 | 128 ms | 2027-01-02T10:22:56Z |  |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2027-01-02T10:23:12Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:24:30Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2027-01-02T10:26:57Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 155 ms | 2027-01-02T10:26:20Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 43 ms | 2027-01-02T10:27:14Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 207 ms | 2027-01-02T10:26:20Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `UNAVAILABLE` | 4 | 200 | 570 ms | 2027-01-02T10:23:25Z | segment: HTTP 404 (stream not found) |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 278 ms | 2027-01-02T10:27:15Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2027-01-02T10:26:15Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2027-01-02T10:27:15Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2027-01-02T10:23:25Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-02T10:23:25Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 113 ms | 2027-01-02T10:23:25Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2027-01-02T10:23:26Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2027-01-02T10:23:27Z |  |
| Chamber TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:26:54Z | no response within 10s |
| Channel 7 | `GEO_RESTRICTED` | 2 | 403 | 39 ms | 2027-01-02T10:25:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 768 ms | 2027-01-02T10:24:19Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 741 ms | 2027-01-02T10:24:14Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 162 ms | 2027-01-02T10:27:12Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 1399 ms | 2027-01-02T10:25:54Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2027-01-02T10:23:27Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 698 ms | 2027-01-02T10:25:58Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:27:22Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 153 ms | 2027-01-02T10:23:09Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 246 ms | 2027-01-02T10:23:12Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNKNOWN` | 2 | 403 | 31 ms | 2027-01-02T10:26:21Z | HTTP 403 forbidden (could be regional limits or access control) |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 587 ms | 2027-01-02T10:23:03Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 782 ms | 2027-01-02T10:24:08Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2027-01-02T10:23:15Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2027-01-02T10:27:14Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 78 ms | 2027-01-02T10:27:42Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 86 ms | 2027-01-02T10:27:59Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 55 ms | 2027-01-02T10:28:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 331 ms | 2027-01-02T10:23:51Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 189 ms | 2027-01-02T10:27:12Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 46 ms | 2027-01-02T10:26:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `UNKNOWN` | 2 | 403 | 108 ms | 2027-01-02T10:27:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 371 ms | 2027-01-02T10:27:19Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 347 ms | 2027-01-02T10:27:46Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 177 ms | 2027-01-02T10:28:01Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 138 ms | 2027-01-02T10:28:10Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 134 ms | 2027-01-02T10:28:17Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 683 ms | 2027-01-02T10:25:06Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | 503 | 11 ms | 2027-01-02T10:26:34Z | HTTP 503 (server error) |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 232 ms | 2027-01-02T10:26:22Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 86 ms | 2027-01-02T10:27:36Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 193 ms | 2027-01-02T10:27:55Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:23:00Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| CTB Perth Movies Channel | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:23:00Z | connection error: ConnectError: All connection attempts failed |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 364 ms | 2027-01-02T10:23:09Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2027-01-02T10:23:07Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2027-01-02T10:25:51Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 1203 ms | 2027-01-02T10:25:42Z |  |
| Das Erste | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2027-01-02T10:26:39Z | 1080p |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-02T10:23:37Z | 1080p |
| DBS TV | `VERIFIED_WORKING` | 5 | 200 | 80 ms | 2027-01-02T10:24:53Z |  |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2027-01-02T10:26:22Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2027-01-02T10:27:34Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 1001 ms | 2027-01-02T10:24:10Z |  |
| Detroit Channel 10 | `UNKNOWN` | 2 | 403 | 102 ms | 2027-01-02T10:26:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 21 | `UNKNOWN` | 2 | 403 | 49 ms | 2027-01-02T10:27:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 22 | `UNKNOWN` | 2 | 403 | 120 ms | 2027-01-02T10:27:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 68 | `UNKNOWN` | 2 | 403 | 76 ms | 2027-01-02T10:28:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 466 ms | 2027-01-02T10:23:08Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 188 ms | 2027-01-02T10:27:53Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 83 ms | 2027-01-02T10:28:03Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 841 ms | 2027-01-02T10:25:54Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 1309 ms | 2027-01-02T10:27:32Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 794 ms | 2027-01-02T10:27:58Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 826 ms | 2027-01-02T10:28:13Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2027-01-02T10:28:22Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 791 ms | 2027-01-02T10:28:32Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 789 ms | 2027-01-02T10:28:41Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 791 ms | 2027-01-02T10:28:50Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 792 ms | 2027-01-02T10:28:58Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 794 ms | 2027-01-02T10:29:07Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 794 ms | 2027-01-02T10:29:16Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 800 ms | 2027-01-02T10:29:25Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 790 ms | 2027-01-02T10:29:33Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 792 ms | 2027-01-02T10:29:42Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 794 ms | 2027-01-02T10:29:51Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 973 ms | 2027-01-02T10:23:28Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 887 ms | 2027-01-02T10:25:30Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 121 ms | 2027-01-02T10:23:15Z | 1080p |
| DR1 | `GEO_RESTRICTED` | 2 | 403 | 79 ms | 2027-01-02T10:26:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| DT Play | `UNAVAILABLE` | 2 | 404 | 633 ms | 2027-01-02T10:23:10Z | HTTP 404 (stream not found) |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 690 ms | 2027-01-02T10:25:23Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2027-01-02T10:26:17Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 638 ms | 2027-01-02T10:25:07Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 198 ms | 2027-01-02T10:26:38Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2027-01-02T10:26:37Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 241 ms | 2027-01-02T10:26:38Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 1140 ms | 2027-01-02T10:24:36Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 656 ms | 2027-01-02T10:27:23Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 841 ms | 2027-01-02T10:24:37Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 885 ms | 2027-01-02T10:27:23Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2027-01-02T10:28:25Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 869 ms | 2027-01-02T10:27:52Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 883 ms | 2027-01-02T10:28:17Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 854 ms | 2027-01-02T10:28:05Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 764 ms | 2027-01-02T10:25:19Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 329 ms | 2027-01-02T10:26:02Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 558 ms | 2027-01-02T10:26:02Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 336 ms | 2027-01-02T10:27:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 165 ms | 2027-01-02T10:23:42Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2027-01-02T10:23:52Z | 1080p |
| eldo.TV | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-02T10:24:56Z |  |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 772 ms | 2027-01-02T10:23:36Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 640 ms | 2027-01-02T10:26:33Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2027-01-02T10:25:56Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 694 ms | 2027-01-02T10:25:30Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 78 ms | 2027-01-02T10:28:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 950 ms | 2027-01-02T10:26:43Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 123 ms | 2027-01-02T10:27:40Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 813 ms | 2027-01-02T10:27:17Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 834 ms | 2027-01-02T10:23:44Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 780 ms | 2027-01-02T10:27:50Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2027-01-02T10:27:48Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 186 ms | 2027-01-02T10:28:02Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2027-01-02T10:28:12Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2027-01-02T10:28:33Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 184 ms | 2027-01-02T10:28:37Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2027-01-02T10:28:24Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2027-01-02T10:27:19Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2027-01-02T10:28:28Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2027-01-02T10:24:00Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2027-01-02T10:28:19Z | 720p |
| Farra Play | `UNAVAILABLE` | 2 | 404 | 137 ms | 2027-01-02T10:25:27Z | HTTP 404 (stream not found) |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2027-01-02T10:22:55Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:23:39Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 172 ms | 2027-01-02T10:26:22Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2027-01-02T10:27:11Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 497 ms | 2027-01-02T10:27:24Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 250 ms | 2027-01-02T10:26:43Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:25:20Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 435 ms | 2027-01-02T10:25:11Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2027-01-02T10:26:23Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 212 ms | 2027-01-02T10:26:23Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2027-01-02T10:28:05Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2027-01-02T10:26:44Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2027-01-02T10:27:58Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2027-01-02T10:27:40Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 653 ms | 2027-01-02T10:25:18Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 532 ms | 2027-01-02T10:22:58Z |  |
| Fun Vision | `VERIFIED_WORKING` | 5 | 200 | 754 ms | 2027-01-02T10:26:31Z | 1080p |
| FX 1 | `TIMEOUT` | 2 | – | – | 2027-01-02T10:24:26Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2027-01-02T10:24:26Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2027-01-02T10:25:11Z | 720p |
| Gi Television | `UNAVAILABLE` | 2 | 530 | 36 ms | 2027-01-02T10:26:43Z | HTTP 530 (server error) |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2027-01-02T10:26:23Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2027-01-02T10:27:40Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2027-01-02T10:28:06Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:26:09Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2027-01-02T10:23:52Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2027-01-02T10:25:43Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 745 ms | 2027-01-02T10:25:43Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2027-01-02T10:26:02Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 1031 ms | 2027-01-02T10:23:28Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 829 ms | 2027-01-02T10:24:14Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 757 ms | 2027-01-02T10:23:29Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 401 ms | 2027-01-02T10:27:07Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 961 ms | 2027-01-02T10:23:16Z | 1080p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:23:29Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:23:08Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNKNOWN` | 2 | 403 | 42 ms | 2027-01-02T10:27:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| HKTV | `GEO_RESTRICTED` | 2 | 403 | 31 ms | 2027-01-02T10:26:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 878 ms | 2027-01-02T10:24:37Z | 352p |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 1029 ms | 2027-01-02T10:24:38Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1347 ms | 2027-01-02T10:24:39Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:24:39Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 998 ms | 2027-01-02T10:24:41Z | 720p |
| HLDG-DTV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:24:41Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 1754 ms | 2027-01-02T10:24:43Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 1202 ms | 2027-01-02T10:24:45Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 2074 ms | 2027-01-02T10:24:45Z |  |
| HOY TV | `GEO_RESTRICTED` | 2 | 403 | 80 ms | 2027-01-02T10:26:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2027-01-02T10:25:20Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2027-01-02T10:23:52Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 930 ms | 2027-01-02T10:23:29Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2027-01-02T10:25:30Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2027-01-02T10:23:35Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 453 ms | 2027-01-02T10:26:10Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1301 ms | 2027-01-02T10:24:15Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2027-01-02T10:24:05Z |  |
| ICONE TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:23:08Z | DNS resolution failed for lecteur.iconetv.bj: [Errno -3] Temporary failure in name resolut |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:23:00Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T10:26:18Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2027-01-02T10:26:03Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 219 ms | 2027-01-02T10:24:05Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-02T10:25:32Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-02T10:27:30Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2027-01-02T10:26:50Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2027-01-02T10:24:15Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T10:23:52Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 1067 ms | 2027-01-02T10:25:32Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 707 ms | 2027-01-02T10:24:04Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2027-01-02T10:26:18Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:27:47Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 921 ms | 2027-01-02T10:26:11Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2027-01-02T10:25:43Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:28:01Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:28:06Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 578 ms | 2027-01-02T10:22:57Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 689 ms | 2027-01-02T10:27:50Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 680 ms | 2027-01-02T10:23:36Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 796 ms | 2027-01-02T10:23:30Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 715 ms | 2027-01-02T10:25:12Z |  |
| Jingmen Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 934 ms | 2027-01-02T10:23:30Z |  |
| Jogja TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:24:10Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 591 ms | 2027-01-02T10:24:28Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 343 ms | 2027-01-02T10:23:34Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 1444 ms | 2027-01-02T10:24:31Z |  |
| Kan 11 | `VERIFIED_WORKING` | 5 | 200 | 1689 ms | 2027-01-02T10:26:46Z | 1080p |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:23:04Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 610 ms | 2027-01-02T10:27:08Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2027-01-02T10:25:06Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 575 ms | 2027-01-02T10:25:32Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2027-01-02T10:26:14Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 610 ms | 2027-01-02T10:26:50Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:23:24Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2027-01-02T10:26:40Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2027-01-02T10:23:12Z |  |
| Kriti TV | `VERIFIED_WORKING` | 5 | 200 | 496 ms | 2027-01-02T10:26:44Z | 1080p |
| KTK | `TIMEOUT` | 2 | – | – | 2027-01-02T10:24:47Z | no response within 10s |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 1187 ms | 2027-01-02T10:24:46Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 673 ms | 2027-01-02T10:26:14Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 172 ms | 2027-01-02T10:26:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 842 ms | 2027-01-02T10:26:44Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 48 ms | 2027-01-02T10:28:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 49 ms | 2027-01-02T10:27:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 53 ms | 2027-01-02T10:27:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 51 ms | 2027-01-02T10:28:19Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 45 ms | 2027-01-02T10:23:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 39 ms | 2027-01-02T10:27:19Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 94 ms | 2027-01-02T10:26:43Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 252 ms | 2027-01-02T10:25:21Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 177 ms | 2027-01-02T10:27:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 177 ms | 2027-01-02T10:26:23Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 778 ms | 2027-01-02T10:26:29Z | 1080p |
| Larivision TV | `UNAVAILABLE` | 2 | 530 | 40 ms | 2027-01-02T10:23:43Z | HTTP 530 (server error) |
| Laura Dave Media TV | `VERIFIED_WORKING` | 5 | 200 | 561 ms | 2027-01-02T10:23:24Z | 720p |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 78 ms | 2027-01-02T10:26:23Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `VERIFIED_WORKING` | 5 | 200 | 55 ms | 2027-01-02T10:24:01Z | 720p |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:25:53Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2027-01-02T10:24:05Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 643 ms | 2027-01-02T10:23:19Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 196 ms | 2027-01-02T10:26:24Z | HTTP 404 (stream not found) |
| LIVExLIVE | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2027-01-02T10:26:24Z | 1080p |
| Love TV | `UNAVAILABLE` | 2 | 404 | 384 ms | 2027-01-02T10:28:01Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2027-01-02T10:24:56Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2027-01-02T10:27:24Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 230 ms | 2027-01-02T10:27:50Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 123 ms | 2027-01-02T10:28:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 155 ms | 2027-01-02T10:28:08Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:24:56Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2027-01-02T10:26:55Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 470 ms | 2027-01-02T10:23:43Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2027-01-02T10:24:57Z | 720p |
| M-Net HD | `UNAVAILABLE` | 2 | 500 | 513 ms | 2027-01-02T10:25:06Z | HTTP 500 (server error) |
| M-Net Info | `UNAVAILABLE` | 2 | 500 | 579 ms | 2027-01-02T10:27:25Z | HTTP 500 (server error) |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 443 ms | 2027-01-02T10:25:07Z | unexpected content type text/html |
| M-Net Sport | `UNAVAILABLE` | 2 | 500 | 365 ms | 2027-01-02T10:27:50Z | HTTP 500 (server error) |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 371 ms | 2027-01-02T10:25:10Z |  |
| Madaniyat | `VERIFIED_WORKING` | 5 | 200 | 979 ms | 2027-01-02T10:27:23Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 41 ms | 2027-01-02T10:23:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 69 ms | 2027-01-02T10:23:39Z | HTTP 403 forbidden (could be regional limits or access control) |
| Master Chefs Academy TV | `VERIFIED_WORKING` | 5 | 200 | 366 ms | 2027-01-02T10:26:18Z |  |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 493 ms | 2027-01-02T10:23:03Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 173 ms | 2027-01-02T10:26:29Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 127 ms | 2027-01-02T10:23:12Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2027-01-02T10:25:54Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 315 ms | 2027-01-02T10:26:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 310 ms | 2027-01-02T10:26:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 291 ms | 2027-01-02T10:26:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 250 ms | 2027-01-02T10:22:57Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 364 ms | 2027-01-02T10:24:27Z |  |
| Metaleitor TV | `UNKNOWN` | 2 | 403 | 182 ms | 2027-01-02T10:27:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 651 ms | 2027-01-02T10:23:18Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2027-01-02T10:25:22Z |  |
| Mir Belogorya | `VERIFIED_WORKING` | 5 | 200 | 578 ms | 2027-01-02T10:25:43Z | 1080p |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 1552 ms | 2027-01-02T10:25:07Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 1517 ms | 2027-01-02T10:27:28Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 1431 ms | 2027-01-02T10:27:54Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 738 ms | 2027-01-02T10:28:10Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2027-01-02T10:26:04Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 605 ms | 2027-01-02T10:25:00Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 571 ms | 2027-01-02T10:27:25Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 907 ms | 2027-01-02T10:25:01Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 414 ms | 2027-01-02T10:23:34Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 764 ms | 2027-01-02T10:24:59Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 822 ms | 2027-01-02T10:24:09Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 617 ms | 2027-01-02T10:25:57Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 738 ms | 2027-01-02T10:24:36Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2027-01-02T10:26:24Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T10:24:04Z | 1080p |
| Nanduti | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2027-01-02T10:25:27Z |  |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 844 ms | 2027-01-02T10:25:44Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 935 ms | 2027-01-02T10:23:57Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 681 ms | 2027-01-02T10:28:07Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2027-01-02T10:25:32Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 746 ms | 2027-01-02T10:26:24Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2027-01-02T10:27:38Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 219 ms | 2027-01-02T10:27:58Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2027-01-02T10:26:25Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2027-01-02T10:23:57Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 341 ms | 2027-01-02T10:23:39Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2027-01-02T10:27:17Z | 1080p |
| NDR Fernsehen Niedersachsen | `VERIFIED_WORKING` | 5 | 200 | 373 ms | 2027-01-02T10:27:46Z | 1080p |
| NDR Fernsehen Schleswig-Holstein | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2027-01-02T10:28:02Z | 1080p |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2027-01-02T10:26:48Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2027-01-02T10:26:49Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 781 ms | 2027-01-02T10:27:15Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 586 ms | 2027-01-02T10:23:31Z |  |
| Nevskiy | `VERIFIED_WORKING` | 5 | 200 | 932 ms | 2027-01-02T10:27:54Z | 720p |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 427 ms | 2027-01-02T10:22:56Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 1926 ms | 2027-01-02T10:25:11Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2027-01-02T10:26:52Z | 720p |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 1086 ms | 2027-01-02T10:23:57Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2027-01-02T10:26:42Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2027-01-02T10:23:10Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 1005 ms | 2027-01-02T10:25:36Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 41 ms | 2027-01-02T10:26:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 664 ms | 2027-01-02T10:23:40Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 187 ms | 2027-01-02T10:26:25Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2027-01-02T10:27:37Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 176 ms | 2027-01-02T10:27:56Z |  |
| NTK TV | `VERIFIED_WORKING` | 5 | 200 | 576 ms | 2027-01-02T10:26:14Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 35 ms | 2027-01-02T10:25:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 28 ms | 2027-01-02T10:27:52Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 37 ms | 2027-01-02T10:27:32Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 39 ms | 2027-01-02T10:28:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2027-01-02T10:23:53Z | 1080p |
| Oireachtas TV | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2027-01-02T10:24:11Z | 720p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2027-01-02T10:23:53Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 1059 ms | 2027-01-02T10:23:41Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 463 ms | 2027-01-02T10:23:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 491 ms | 2027-01-02T10:27:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `UNAVAILABLE` | 2 | 404 | 1191 ms | 2027-01-02T10:24:15Z | HTTP 404 (stream not found) |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 154 ms | 2027-01-02T10:25:22Z | 1080p |
| ONE | `GEO_RESTRICTED` | 2 | 403 | 364 ms | 2027-01-02T10:26:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2027-01-02T10:28:06Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 1019 ms | 2027-01-02T10:26:11Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 1473 ms | 2027-01-02T10:22:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2027-01-02T10:22:54Z | 720p |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 690 ms | 2027-01-02T10:22:54Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T10:23:19Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 1150 ms | 2027-01-02T10:24:47Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2027-01-02T10:24:27Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 727 ms | 2027-01-02T10:24:51Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 665 ms | 2027-01-02T10:24:02Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 228 ms | 2027-01-02T10:26:25Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2027-01-02T10:23:17Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 779 ms | 2027-01-02T10:25:29Z | 1080p |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 423 ms | 2027-01-02T10:27:16Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 413 ms | 2027-01-02T10:24:11Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2027-01-02T10:28:05Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2027-01-02T10:28:13Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2027-01-02T10:27:38Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2027-01-02T10:27:56Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2027-01-02T10:26:25Z | 720p |
| PBS | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-02T10:26:25Z | 1080p |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 774 ms | 2027-01-02T10:24:30Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2027-01-02T10:27:23Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 576 ms | 2027-01-02T10:27:51Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2027-01-02T10:26:11Z | no response within 10s |
| Perviy otdel | `VERIFIED_WORKING` | 5 | 200 | 601 ms | 2027-01-02T10:28:06Z | 720p |
| Pes | `VERIFIED_WORKING` | 5 | 200 | 438 ms | 2027-01-02T10:28:17Z | 720p |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 319 ms | 2027-01-02T10:26:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2027-01-02T10:28:12Z | 480p |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 163 ms | 2027-01-02T10:22:54Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 1013 ms | 2027-01-02T10:23:36Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 931 ms | 2027-01-02T10:26:05Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 1828 ms | 2027-01-02T10:27:33Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 906 ms | 2027-01-02T10:27:59Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 1249 ms | 2027-01-02T10:28:13Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 925 ms | 2027-01-02T10:28:22Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 1465 ms | 2027-01-02T10:28:28Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 907 ms | 2027-01-02T10:28:37Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 441 ms | 2027-01-02T10:24:32Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2027-01-02T10:24:16Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2027-01-02T10:25:01Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:25:02Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2027-01-02T10:27:00Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2027-01-02T10:27:42Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2027-01-02T10:28:01Z |  |
| Qmusic | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2027-01-02T10:25:13Z | 720p |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2027-01-02T10:24:48Z | no response within 10s |
| QPVN | `UNAVAILABLE` | 3 | 200 | 1581 ms | 2027-01-02T10:26:29Z | variant playlist: HTTP 404 (stream not found) |
| QTV Gambia | `UNAVAILABLE` | 2 | 404 | 1783 ms | 2027-01-02T10:24:03Z | HTTP 404 (stream not found) |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2027-01-02T10:25:53Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 47 ms | 2027-01-02T10:28:05Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2027-01-02T10:25:14Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2027-01-02T10:24:06Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2027-01-02T10:24:30Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2027-01-02T10:23:20Z | 1080p |
| Radio Ticino Channel | `VERIFIED_WORKING` | 5 | 200 | 342 ms | 2027-01-02T10:23:18Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 1437 ms | 2027-01-02T10:25:14Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 386 ms | 2027-01-02T10:25:25Z | 1080p |
| Radyo Gunes | `VERIFIED_WORKING` | 5 | 200 | 442 ms | 2027-01-02T10:26:06Z |  |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 158 ms | 2027-01-02T10:28:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 211 ms | 2027-01-02T10:28:01Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 240 ms | 2027-01-02T10:24:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 213 ms | 2027-01-02T10:24:31Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 196 ms | 2027-01-02T10:28:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 199 ms | 2027-01-02T10:27:23Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 240 ms | 2027-01-02T10:28:12Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 54 ms | 2027-01-02T10:26:50Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 158 ms | 2027-01-02T10:28:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 151 ms | 2027-01-02T10:28:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 161 ms | 2027-01-02T10:28:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 213 ms | 2027-01-02T10:27:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 156 ms | 2027-01-02T10:28:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:24:09Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2027-01-02T10:26:26Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 304 ms | 2027-01-02T10:26:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 307 ms | 2027-01-02T10:26:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `VERIFIED_WORKING` | 5 | 200 | 1006 ms | 2027-01-02T10:25:45Z | 576p |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 237 ms | 2027-01-02T10:26:26Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2027-01-02T10:25:32Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 157 ms | 2027-01-02T10:22:54Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 773 ms | 2027-01-02T10:26:40Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 986 ms | 2027-01-02T10:24:03Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 49 ms | 2027-01-02T10:28:10Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 380 ms | 2027-01-02T10:28:17Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2027-01-02T10:26:45Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 383 ms | 2027-01-02T10:26:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2027-01-02T10:24:57Z | 1080p |
| RTL Tele Letzebuerg | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2027-01-02T10:24:57Z | 1080p |
| RTL Web Radio TV | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2027-01-02T10:24:58Z | 1080p |
| RTL Zwee | `VERIFIED_WORKING` | 5 | 200 | 145 ms | 2027-01-02T10:27:24Z | 1080p |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 1116 ms | 2027-01-02T10:23:04Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 1102 ms | 2027-01-02T10:23:05Z | 480p |
| RTRS plus | `VERIFIED_WORKING` | 5 | 200 | 794 ms | 2027-01-02T10:23:02Z | 720p |
| RTRS TV | `UNAVAILABLE` | 2 | 404 | 497 ms | 2027-01-02T10:23:02Z | HTTP 404 (stream not found) |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 208 ms | 2027-01-02T10:25:15Z | 1080p |
| RTV Noord | `VERIFIED_WORKING` | 5 | 200 | 138 ms | 2027-01-02T10:26:57Z | 1080p |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 854 ms | 2027-01-02T10:25:36Z |  |
| RTV Utrecht | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-02T10:26:57Z | 1080p |
| RTV Zenica | `VERIFIED_WORKING` | 5 | 200 | 932 ms | 2027-01-02T10:23:02Z |  |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 692 ms | 2027-01-02T10:25:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 411 ms | 2027-01-02T10:24:21Z | 1080p |
| S1 | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2027-01-02T10:27:31Z |  |
| S4C | `GEO_RESTRICTED` | 2 | 403 | 62 ms | 2027-01-02T10:27:11Z | HTTP 403 for a stream known or hinted to be region-limited |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 805 ms | 2027-01-02T10:24:10Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 1096 ms | 2027-01-02T10:25:48Z | 1080p |
| Samarra TV | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2027-01-02T10:24:21Z | 576p |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 1245 ms | 2027-01-02T10:26:47Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 1193 ms | 2027-01-02T10:27:41Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2027-01-02T10:23:17Z |  |
| Señal Colombia | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2027-01-02T10:26:35Z |  |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-02T10:26:51Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 857 ms | 2027-01-02T10:25:32Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 438 ms | 2027-01-02T10:22:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 309 ms | 2027-01-02T10:26:28Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:22:54Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-02T10:24:22Z | 1080p |
| Shandong TV Life Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:23:31Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shandong TV Qilu Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:27:15Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2027-01-02T10:25:48Z | 1080p |
| Shef | `VERIFIED_WORKING` | 5 | 200 | 528 ms | 2027-01-02T10:28:22Z | 720p |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 449 ms | 2027-01-02T10:24:06Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 142 ms | 2027-01-02T10:23:01Z |  |
| Sigma TV | `UNAVAILABLE` | 2 | 404 | 712 ms | 2027-01-02T10:23:36Z | HTTP 404 (stream not found) |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 846 ms | 2027-01-02T10:26:12Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 837 ms | 2027-01-02T10:27:15Z |  |
| Skoraya pomoshch | `VERIFIED_WORKING` | 5 | 200 | 583 ms | 2027-01-02T10:28:29Z | 720p |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2027-01-02T10:22:54Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 142 ms | 2027-01-02T10:22:54Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-02T10:26:08Z | 720p |
| SNN TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:24:27Z | no response within 10s |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 483 ms | 2027-01-02T10:23:20Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2027-01-02T10:24:04Z |  |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2027-01-02T10:28:16Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:26:06Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNKNOWN` | 2 | 403 | 70 ms | 2027-01-02T10:27:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2027-01-02T10:26:44Z |  |
| Stingray Classica | `VERIFIED_WORKING` | 5 | 200 | 73 ms | 2027-01-02T10:23:17Z | 1080p |
| Stingray DJAZZ | `VERIFIED_WORKING` | 5 | 200 | 75 ms | 2027-01-02T10:27:14Z | 1080p |
| Stingray Everything '80s | `VERIFIED_WORKING` | 5 | 200 | 80 ms | 2027-01-02T10:27:43Z | 1080p |
| Stingray Hit List | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-02T10:28:00Z | 1080p |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2027-01-02T10:28:07Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2027-01-02T10:28:16Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 52 ms | 2027-01-02T10:28:20Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 52 ms | 2027-01-02T10:28:23Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2027-01-02T10:28:26Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 78 ms | 2027-01-02T10:28:29Z | 1080p |
| Stingray The Spa | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2027-01-02T10:28:32Z | 1080p |
| Stingray Today's K-Pop | `VERIFIED_WORKING` | 5 | 200 | 73 ms | 2027-01-02T10:28:36Z | 1080p |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1960 ms | 2027-01-02T10:25:55Z | 1080p |
| Streekstad Central | `VERIFIED_WORKING` | 5 | 200 | 470 ms | 2027-01-02T10:25:15Z |  |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 425 ms | 2027-01-02T10:27:46Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 703 ms | 2027-01-02T10:27:15Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 50 ms | 2027-01-02T10:27:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 52 ms | 2027-01-02T10:27:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 48 ms | 2027-01-02T10:27:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `VERIFIED_WORKING` | 5 | 200 | 565 ms | 2027-01-02T10:22:59Z | 1080p |
| Swamiji TV Australian | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2027-01-02T10:27:14Z | 1080p |
| Swamiji TV European | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2027-01-02T10:27:45Z | 1080p |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 292 ms | 2027-01-02T10:26:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 317 ms | 2027-01-02T10:26:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 210 ms | 2027-01-02T10:28:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 745 ms | 2027-01-02T10:22:57Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 393 ms | 2027-01-02T10:26:38Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 264 ms | 2027-01-02T10:24:54Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2027-01-02T10:26:29Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2027-01-02T10:27:21Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2027-01-02T10:27:50Z | 720p |
| TBCN | `UNKNOWN` | 2 | 403 | 46 ms | 2027-01-02T10:26:28Z | HTTP 403 forbidden (could be regional limits or access control) |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 1183 ms | 2027-01-02T10:24:47Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2027-01-02T10:25:37Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2027-01-02T10:27:29Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2027-01-02T10:28:49Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2027-01-02T10:28:02Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2027-01-02T10:28:26Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 394 ms | 2027-01-02T10:23:54Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 719 ms | 2027-01-02T10:25:33Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 702 ms | 2027-01-02T10:25:36Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 423 ms | 2027-01-02T10:24:06Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 48 ms | 2027-01-02T10:28:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:24:01Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 679 ms | 2027-01-02T10:26:12Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:25:22Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 44 ms | 2027-01-02T10:26:43Z | HTTP 400 |
| TeleMia Extra | `UNAVAILABLE` | 2 | 404 | 554 ms | 2027-01-02T10:27:23Z | HTTP 404 (stream not found) |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 555 ms | 2027-01-02T10:24:31Z |  |
| Telemotril | `UNAVAILABLE` | 2 | 404 | 366 ms | 2027-01-02T10:23:55Z | HTTP 404 (stream not found) |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 1005 ms | 2027-01-02T10:24:31Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2027-01-02T10:26:28Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2027-01-02T10:23:02Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 607 ms | 2027-01-02T10:25:26Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 494 ms | 2027-01-02T10:25:36Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2027-01-02T10:25:02Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:24:31Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 479 ms | 2027-01-02T10:26:07Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 1679 ms | 2027-01-02T10:26:30Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 1517 ms | 2027-01-02T10:25:56Z | 1080p |
| The Indie Beat Television | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2027-01-02T10:26:28Z | 720p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 129 ms | 2027-01-02T10:27:42Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 1039 ms | 2027-01-02T10:24:16Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 500 | 141 ms | 2027-01-02T10:24:10Z | HTTP 500 (server error) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2027-01-02T10:23:56Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 337 ms | 2027-01-02T10:27:32Z | HTTP 401 (authentication required) |
| TJK TV | `UNAVAILABLE` | 2 | 404 | 946 ms | 2027-01-02T10:26:07Z | HTTP 404 (stream not found) |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 221 ms | 2027-01-02T10:24:04Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2027-01-02T10:27:24Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 61 ms | 2027-01-02T10:27:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 843 ms | 2027-01-02T10:25:56Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2027-01-02T10:25:07Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 789 ms | 2027-01-02T10:27:23Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 882 ms | 2027-01-02T10:25:23Z | 1080p |
| TRT 1 | `UNAVAILABLE` | 4 | 200 | 424 ms | 2027-01-02T10:27:05Z | segment: HTTP 404 (stream not found) |
| TRT 2 | `UNAVAILABLE` | 4 | 200 | 397 ms | 2027-01-02T10:27:08Z | segment: HTTP 404 (stream not found) |
| TRT Arabi | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2027-01-02T10:27:07Z | 1440p |
| TRT Avaz | `UNAVAILABLE` | 4 | 200 | 177 ms | 2027-01-02T10:27:09Z | segment: HTTP 404 (stream not found) |
| TRT Belgesel | `UNKNOWN` | 2 | 403 | 33 ms | 2027-01-02T10:27:06Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 171 ms | 2027-01-02T10:27:06Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 507 ms | 2027-01-02T10:27:07Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 297 ms | 2027-01-02T10:27:09Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `VERIFIED_WORKING` | 5 | 200 | 493 ms | 2027-01-02T10:27:10Z | 720p |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 580 ms | 2027-01-02T10:27:05Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 172 ms | 2027-01-02T10:27:10Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2027-01-02T10:27:06Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 86 ms | 2027-01-02T10:27:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 483 ms | 2027-01-02T10:27:10Z | 1440p |
| TRT World | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2027-01-02T10:27:05Z | 1440p |
| TSV | `UNKNOWN` | 2 | 403 | 871 ms | 2027-01-02T10:25:04Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 619 ms | 2027-01-02T10:26:07Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2027-01-02T10:23:42Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 644 ms | 2027-01-02T10:26:31Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 37 ms | 2027-01-02T10:25:10Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2027-01-02T10:23:13Z | no response within 10s |
| TV Câmara | `VERIFIED_WORKING` | 5 | 200 | 1140 ms | 2027-01-02T10:26:32Z | 1080p |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2027-01-02T10:23:43Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2027-01-02T10:23:12Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 640 ms | 2027-01-02T10:26:08Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 822 ms | 2027-01-02T10:25:37Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 1123 ms | 2027-01-02T10:23:44Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 658 ms | 2027-01-02T10:25:53Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 663 ms | 2027-01-02T10:25:10Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 735 ms | 2027-01-02T10:25:38Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2027-01-02T10:25:48Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2027-01-02T10:25:16Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 563 ms | 2027-01-02T10:23:20Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2027-01-02T10:23:04Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 847 ms | 2027-01-02T10:26:32Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:22:57Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2027-01-02T10:25:50Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2027-01-02T10:26:50Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 62 ms | 2027-01-02T10:26:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 76 ms | 2027-01-02T10:24:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 65 ms | 2027-01-02T10:27:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 62 ms | 2027-01-02T10:27:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 113 ms | 2027-01-02T10:28:01Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 182 ms | 2027-01-02T10:28:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 343 ms | 2027-01-02T10:28:12Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 1115 ms | 2027-01-02T10:26:12Z | HTTP 404 (stream not found) |
| TVC Benin | `UNKNOWN` | 2 | 403 | 29 ms | 2027-01-02T10:23:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 340 ms | 2027-01-02T10:26:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 391 ms | 2027-01-02T10:27:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 382 ms | 2027-01-02T10:27:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 384 ms | 2027-01-02T10:26:56Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2027-01-02T10:27:19Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 387 ms | 2027-01-02T10:27:47Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 860 ms | 2027-01-02T10:28:16Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 392 ms | 2027-01-02T10:28:01Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 1039 ms | 2027-01-02T10:26:33Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-02T10:28:08Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2027-01-02T10:25:26Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2027-01-02T10:25:26Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 1402 ms | 2027-01-02T10:24:11Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 801 ms | 2027-01-02T10:23:13Z |  |
| TVM Internacional | `VERIFIED_WORKING` | 5 | 200 | 857 ms | 2027-01-02T10:27:28Z |  |
| TVM | `AUTH_REQUIRED` | 2 | 401 | 682 ms | 2027-01-02T10:25:09Z | HTTP 401 (authentication required) |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 1984 ms | 2027-01-02T10:25:10Z |  |
| TVMnews+ | `UNKNOWN` | 2 | 403 | 467 ms | 2027-01-02T10:25:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVMsport+ | `UNKNOWN` | 2 | 403 | 475 ms | 2027-01-02T10:27:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 411 ms | 2027-01-02T10:27:19Z | 1440p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 362 ms | 2027-01-02T10:27:01Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2027-01-02T10:27:01Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-02T10:27:01Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2027-01-02T10:27:02Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2027-01-02T10:27:03Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 194 ms | 2027-01-02T10:27:02Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2027-01-02T10:27:02Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2027-01-02T10:26:56Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2027-01-02T10:27:04Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 169 ms | 2027-01-02T10:27:05Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 521 ms | 2027-01-02T10:26:46Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 705 ms | 2027-01-02T10:27:42Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 437 ms | 2027-01-02T10:25:16Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 232 ms | 2027-01-02T10:27:28Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 379 ms | 2027-01-02T10:27:51Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `INVALID_STREAM` | 3 | 200 | 412 ms | 2027-01-02T10:28:02Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Klompezaal | `INVALID_STREAM` | 3 | 200 | 585 ms | 2027-01-02T10:28:09Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 326 ms | 2027-01-02T10:28:13Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `INVALID_STREAM` | 3 | 200 | 265 ms | 2027-01-02T10:28:18Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 214 ms | 2027-01-02T10:28:21Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `INVALID_STREAM` | 3 | 200 | 316 ms | 2027-01-02T10:28:23Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2027-01-02T10:25:18Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 298 ms | 2027-01-02T10:28:24Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 148 ms | 2027-01-02T10:28:27Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2027-01-02T10:23:20Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 632 ms | 2027-01-02T10:24:50Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 73 ms | 2027-01-02T10:25:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 214 ms | 2027-01-02T10:26:51Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:25:10Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 1299 ms | 2027-01-02T10:25:48Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 585 ms | 2027-01-02T10:25:05Z | 1080p |
| UTRK | `VERIFIED_WORKING` | 5 | 200 | 978 ms | 2027-01-02T10:27:52Z |  |
| UTV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:23:44Z | connection error: ConnectError: All connection attempts failed |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2027-01-02T10:23:44Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 622 ms | 2027-01-02T10:27:18Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 401 ms | 2027-01-02T10:27:49Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 395 ms | 2027-01-02T10:28:02Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 896 ms | 2027-01-02T10:23:56Z |  |
| VH010 Robot Music Television | `VERIFIED_WORKING` | 5 | 200 | 373 ms | 2027-01-02T10:28:01Z | 540p |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 897 ms | 2027-01-02T10:24:58Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 687 ms | 2027-01-02T10:24:29Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 665 ms | 2027-01-02T10:24:17Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:25:49Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 547 ms | 2027-01-02T10:25:06Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 675 ms | 2027-01-02T10:26:45Z | 720p |
| VSCTV | `UNKNOWN` | 2 | 403 | 49 ms | 2027-01-02T10:26:28Z | HTTP 403 forbidden (could be regional limits or access control) |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 746 ms | 2027-01-02T10:25:19Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 742 ms | 2027-01-02T10:23:23Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 846 ms | 2027-01-02T10:24:18Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2027-01-02T10:26:28Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 345 ms | 2027-01-02T10:26:41Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:26:28Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2027-01-02T10:27:53Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-02T10:28:03Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2027-01-02T10:27:33Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2027-01-02T10:28:10Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-02T10:27:11Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 357 ms | 2027-01-02T10:26:28Z | unsafe URL in manifest: port 3594 not allowed |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2027-01-02T10:22:56Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 87 ms | 2027-01-02T10:27:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 60 ms | 2027-01-02T10:26:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 225 ms | 2027-01-02T10:27:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2027-01-02T10:23:42Z | 720p |
| YourTime TV | `VERIFIED_WORKING` | 5 | 200 | 456 ms | 2027-01-02T10:24:27Z | 1080p |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2027-01-02T10:28:20Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2027-01-02T10:28:24Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2027-01-02T10:26:13Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-02T10:26:08Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 1054 ms | 2027-01-02T10:24:18Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 1035 ms | 2027-01-02T10:27:22Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 1095 ms | 2027-01-02T10:27:52Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 295 ms | 2027-01-02T10:26:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `GEO_RESTRICTED` | 2 | 403 | 294 ms | 2027-01-02T10:26:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 317 ms | 2027-01-02T10:26:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `VERIFIED_WORKING` | 5 | 200 | 75 ms | 2027-01-02T10:28:39Z | 1080p |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 504 ms | 2027-01-02T10:25:18Z | HTTP 404 (stream not found) |
| ZikaTV | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2027-01-02T10:24:02Z |  |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 1086 ms | 2027-01-02T10:28:07Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-02T10:25:08Z |  |

## Changes since the previous run

Compared with the run at 2027-01-02T00:51:11Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 6 |
| Newly quarantined | 3 |
| Restored (verified again after quarantine) | 3 |
| Removed from publication | 0 |

Published 683 · verified playlist 608 · quarantined 161 · pending authorization 0 · integrity OK. Details: `reports/changes.md`.

Tiers: official 683 (608 verified) · community 5508 verified / 771 untested · free VOD 16461 items.

**Needs attention:**

- 3 channel(s) newly quarantined (failing repeatedly)
