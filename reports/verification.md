# Verification report

- Run: `run-20261222T101245Z`
- Started: 2026-12-22T10:12:45Z (UTC) · Finished: 2026-12-22T10:20:09Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 863

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 2 |
| `GEO_RESTRICTED` | 69 |
| `INVALID_STREAM` | 9 |
| `TIMEOUT` | 33 |
| `UNAVAILABLE` | 153 |
| `UNKNOWN` | 53 |
| `VERIFIED_WORKING` | 544 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:15:26Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 27 ms | 2026-12-22T10:14:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 12 ms | 2026-12-22T10:13:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-22T10:16:51Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2026-12-22T10:14:14Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 371 ms | 2026-12-22T10:13:38Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-22T10:15:34Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2026-12-22T10:16:00Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2026-12-22T10:17:04Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 459 ms | 2026-12-22T10:17:22Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 308 ms | 2026-12-22T10:17:28Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 99 ms | 2026-12-22T10:17:33Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-22T10:17:39Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2026-12-22T10:17:43Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2026-12-22T10:17:48Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2026-12-22T10:17:52Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2026-12-22T10:17:57Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 223 ms | 2026-12-22T10:16:23Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 32 ms | 2026-12-22T10:16:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 15 ms | 2026-12-22T10:17:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 35 ms | 2026-12-22T10:17:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2026-12-22T10:16:23Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2026-12-22T10:17:08Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 227 ms | 2026-12-22T10:16:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 272 ms | 2026-12-22T10:13:51Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2026-12-22T10:13:51Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-22T10:15:40Z |  |
| 5 minut tishiny | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:26Z | connection error: ConnectError: All connection attempts failed |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-22T10:13:09Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 1156 ms | 2026-12-22T10:15:26Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 22 ms | 2026-12-22T10:13:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 274 ms | 2026-12-22T10:15:03Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:12:45Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 29 ms | 2026-12-22T10:14:02Z |  |
| Abai TV | `UNKNOWN` | 4 | 200 | 531 ms | 2026-12-22T10:16:32Z | request budget exhausted |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-22T10:12:45Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 53 ms | 2026-12-22T10:16:47Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 2535 ms | 2026-12-22T10:14:24Z |  |
| ACN TV | `VERIFIED_WORKING` | 5 | 200 | 72 ms | 2026-12-22T10:13:15Z |  |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 303 ms | 2026-12-22T10:15:55Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:14:10Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2026-12-22T10:15:56Z |  |
| Afontovo | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:26Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2026-12-22T10:17:55Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 123 ms | 2026-12-22T10:17:59Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2026-12-22T10:14:49Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2026-12-22T10:13:51Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 114 ms | 2026-12-22T10:12:45Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2026-12-22T10:17:11Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2026-12-22T10:17:24Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2026-12-22T10:16:48Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-22T10:16:35Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 234 ms | 2026-12-22T10:16:35Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2026-12-22T10:16:36Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2026-12-22T10:15:15Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2026-12-22T10:14:03Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2026-12-22T10:14:10Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2026-12-22T10:12:46Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 150 ms | 2026-12-22T10:13:39Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:17:00Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:12:48Z | no response within 10s |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:16:29Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `UNAVAILABLE` | 4 | 200 | 100 ms | 2026-12-22T10:15:08Z | connection error: ConnectError |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 1035 ms | 2026-12-22T10:15:56Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 285 ms | 2026-12-22T10:13:52Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2026-12-22T10:15:27Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 577 ms | 2026-12-22T10:17:01Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 425 ms | 2026-12-22T10:17:18Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 667 ms | 2026-12-22T10:17:29Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 591 ms | 2026-12-22T10:17:38Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 671 ms | 2026-12-22T10:17:43Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 667 ms | 2026-12-22T10:17:48Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2026-12-22T10:17:52Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 558 ms | 2026-12-22T10:17:58Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2026-12-22T10:18:02Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2026-12-22T10:18:06Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2026-12-22T10:18:10Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2026-12-22T10:18:14Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 413 ms | 2026-12-22T10:18:17Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2026-12-22T10:18:21Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 343 ms | 2026-12-22T10:18:25Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-22T10:18:29Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 383 ms | 2026-12-22T10:18:33Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2026-12-22T10:18:36Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 887 ms | 2026-12-22T10:18:47Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-22T10:18:43Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2026-12-22T10:18:54Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 384 ms | 2026-12-22T10:18:58Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 767 ms | 2026-12-22T10:19:05Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 559 ms | 2026-12-22T10:19:14Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 1464 ms | 2026-12-22T10:19:23Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 653 ms | 2026-12-22T10:19:30Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2026-12-22T10:19:36Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2026-12-22T10:19:47Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 384 ms | 2026-12-22T10:20:09Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:14:21Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:16:24Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 254 ms | 2026-12-22T10:13:29Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 817 ms | 2026-12-22T10:14:23Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-22T10:16:31Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 231 ms | 2026-12-22T10:16:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 247 ms | 2026-12-22T10:17:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:15:36Z | no response within 10s |
| Asharq News | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:35Z | connection error: ConnectError: All connection attempts failed |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:14:44Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2026-12-22T10:15:27Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 619 ms | 2026-12-22T10:17:00Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2026-12-22T10:15:49Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2026-12-22T10:13:39Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 68 ms | 2026-12-22T10:16:00Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-22T10:15:12Z | 720p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2026-12-22T10:16:36Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 645 ms | 2026-12-22T10:17:09Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:13:58Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2026-12-22T10:16:54Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-22T10:13:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2026-12-22T10:14:16Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 277 ms | 2026-12-22T10:14:17Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 345 ms | 2026-12-22T10:16:00Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 105 ms | 2026-12-22T10:13:07Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 2148 ms | 2026-12-22T10:13:16Z |  |
| Bailen TV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:13:40Z | no response within 10s |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 263 ms | 2026-12-22T10:12:51Z | 1080p |
| Balabol | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:00Z | connection error: ConnectError: All connection attempts failed |
| Balapan | `UNKNOWN` | 4 | 200 | 565 ms | 2026-12-22T10:16:32Z | request budget exhausted |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-22T10:12:54Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 674 ms | 2026-12-22T10:15:17Z |  |
| BATV Government TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:03Z | connection error: ConnectError: All connection attempts failed |
| BATV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:01Z | connection error: ConnectError: All connection attempts failed |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 345 ms | 2026-12-22T10:15:55Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-22T10:15:03Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 757 ms | 2026-12-22T10:12:56Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 591 ms | 2026-12-22T10:15:12Z | 450p |
| BIG Civic Channel | `UNKNOWN` | 2 | 403 | 18 ms | 2026-12-22T10:16:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 530 ms | 2026-12-22T10:16:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 539 ms | 2026-12-22T10:17:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:14:01Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Kids | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:16:53Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Lifestyle | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:17:14Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 218 ms | 2026-12-22T10:15:49Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 39 ms | 2026-12-22T10:16:02Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 38 ms | 2026-12-22T10:16:45Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1145 ms | 2026-12-22T10:16:11Z |  |
| Bonce TV | `VERIFIED_WORKING` | 5 | 200 | 85 ms | 2026-12-22T10:13:25Z | 480p |
| Botflix News Network | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:02Z | connection error: ConnectError: All connection attempts failed |
| Botflix Radioo | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:03Z | connection error: ConnectError: All connection attempts failed |
| Botflix TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:17Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:50Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen Süd | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:12Z | connection error: ConnectError: All connection attempts failed |
| BTB Info | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:13Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| BTB | `INVALID_STREAM` | 3 | 200 | 357 ms | 2026-12-22T10:15:13Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 220 ms | 2026-12-22T10:13:23Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:13:10Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2026-12-22T10:13:42Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2026-12-22T10:14:50Z | 720p |
| BX Arts | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:09Z | connection error: ConnectError: All connection attempts failed |
| BX Culture | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:45Z | connection error: ConnectError: All connection attempts failed |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 866 ms | 2026-12-22T10:16:09Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 49 ms | 2026-12-22T10:15:02Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 13 ms | 2026-12-22T10:17:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2026-12-22T10:12:48Z |  |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2026-12-22T10:15:15Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 88 ms | 2026-12-22T10:13:56Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-22T10:13:42Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:15:03Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 55 ms | 2026-12-22T10:13:34Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:13:23Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 146 ms | 2026-12-22T10:13:04Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 81 ms | 2026-12-22T10:16:09Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2026-12-22T10:14:58Z | no response within 10s |
| Canal Once | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:34Z | connection error: ConnectError: All connection attempts failed |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2026-12-22T10:13:42Z | 360p |
| Canal Pulpo TV | `VERIFIED_WORKING` | 5 | 200 | 76 ms | 2026-12-22T10:12:48Z |  |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-22T10:13:04Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:14:20Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `UNAVAILABLE` | 2 | 404 | 320 ms | 2026-12-22T10:16:34Z | HTTP 404 (stream not found) |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2026-12-22T10:16:02Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 16 ms | 2026-12-22T10:16:48Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 18 ms | 2026-12-22T10:16:02Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `UNAVAILABLE` | 4 | 200 | 400 ms | 2026-12-22T10:13:16Z | segment: HTTP 404 (stream not found) |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-22T10:16:49Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 334 ms | 2026-12-22T10:15:57Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 546 ms | 2026-12-22T10:16:49Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 25 ms | 2026-12-22T10:13:16Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2026-12-22T10:13:16Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2026-12-22T10:13:18Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2026-12-22T10:13:18Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2026-12-22T10:13:18Z |  |
| Chamber TV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:16:33Z | no response within 10s |
| Channel 7 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:37Z | connection error: ConnectError: All connection attempts failed |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 199 ms | 2026-12-22T10:14:11Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2026-12-22T10:14:04Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 160 ms | 2026-12-22T10:16:47Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 1045 ms | 2026-12-22T10:15:37Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2026-12-22T10:13:19Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 612 ms | 2026-12-22T10:15:40Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:16:54Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 57 ms | 2026-12-22T10:12:59Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 273 ms | 2026-12-22T10:13:05Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:03Z | connection error: ConnectError: All connection attempts failed |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2026-12-22T10:12:54Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 843 ms | 2026-12-22T10:14:00Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2026-12-22T10:13:07Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 28 ms | 2026-12-22T10:16:48Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 19 ms | 2026-12-22T10:17:11Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 50 ms | 2026-12-22T10:17:23Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-22T10:17:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 292 ms | 2026-12-22T10:13:43Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-22T10:16:47Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 30 ms | 2026-12-22T10:16:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `UNKNOWN` | 2 | 403 | 51 ms | 2026-12-22T10:16:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 404 ms | 2026-12-22T10:16:51Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 339 ms | 2026-12-22T10:17:14Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 271 ms | 2026-12-22T10:17:24Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 393 ms | 2026-12-22T10:17:32Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 313 ms | 2026-12-22T10:17:38Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 583 ms | 2026-12-22T10:14:55Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:17Z | connection error: ConnectError: All connection attempts failed |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 51 ms | 2026-12-22T10:16:03Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2026-12-22T10:17:05Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 88 ms | 2026-12-22T10:17:20Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:12:51Z | connection error: ConnectError: All connection attempts failed |
| CTB Perth Movies Channel | `TIMEOUT` | 2 | – | – | 2026-12-22T10:12:51Z | no response within 10s |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2026-12-22T10:12:59Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2026-12-22T10:12:58Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 39 ms | 2026-12-22T10:15:35Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 762 ms | 2026-12-22T10:15:27Z |  |
| Das Erste | `VERIFIED_WORKING` | 5 | 200 | 231 ms | 2026-12-22T10:16:20Z | 1080p |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 285 ms | 2026-12-22T10:13:29Z | 1080p |
| DBS TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:14:44Z | connection error: ConnectError: All connection attempts failed |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2026-12-22T10:16:03Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 30 ms | 2026-12-22T10:17:04Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 1129 ms | 2026-12-22T10:14:01Z |  |
| Detroit Channel 10 | `UNKNOWN` | 2 | 403 | 73 ms | 2026-12-22T10:16:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 21 | `UNKNOWN` | 2 | 403 | 154 ms | 2026-12-22T10:17:04Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 22 | `UNKNOWN` | 2 | 403 | 29 ms | 2026-12-22T10:17:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 68 | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-22T10:17:25Z | HTTP 403 forbidden (could be regional limits or access control) |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 524 ms | 2026-12-22T10:12:59Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2026-12-22T10:17:18Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2026-12-22T10:17:27Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2026-12-22T10:15:37Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-22T10:17:02Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 1319 ms | 2026-12-22T10:17:23Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 785 ms | 2026-12-22T10:17:37Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 783 ms | 2026-12-22T10:17:46Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 1040 ms | 2026-12-22T10:17:55Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 783 ms | 2026-12-22T10:18:04Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2026-12-22T10:18:13Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2026-12-22T10:18:22Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2026-12-22T10:18:31Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 782 ms | 2026-12-22T10:18:40Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-22T10:18:49Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 796 ms | 2026-12-22T10:18:58Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2026-12-22T10:19:07Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-22T10:19:16Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1718 ms | 2026-12-22T10:13:19Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2026-12-22T10:15:17Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 86 ms | 2026-12-22T10:13:08Z | 1080p |
| DR1 | `GEO_RESTRICTED` | 2 | 403 | 99 ms | 2026-12-22T10:16:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| DT Play | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-22T10:13:00Z |  |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 776 ms | 2026-12-22T10:15:11Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 568 ms | 2026-12-22T10:15:58Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 768 ms | 2026-12-22T10:14:57Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2026-12-22T10:16:19Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2026-12-22T10:16:18Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2026-12-22T10:16:19Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 1305 ms | 2026-12-22T10:14:24Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 1247 ms | 2026-12-22T10:16:55Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 1057 ms | 2026-12-22T10:14:25Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 1032 ms | 2026-12-22T10:16:55Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 1011 ms | 2026-12-22T10:17:48Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 948 ms | 2026-12-22T10:17:18Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 942 ms | 2026-12-22T10:17:40Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 957 ms | 2026-12-22T10:17:30Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2026-12-22T10:15:09Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-22T10:15:44Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2026-12-22T10:15:44Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 360 ms | 2026-12-22T10:17:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 70 ms | 2026-12-22T10:13:34Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 414 ms | 2026-12-22T10:13:43Z | 1080p |
| eldo.TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:14:46Z | connection error: ConnectError: All connection attempts failed |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 551 ms | 2026-12-22T10:13:28Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2026-12-22T10:16:14Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2026-12-22T10:15:39Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2026-12-22T10:15:17Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 15 ms | 2026-12-22T10:17:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-22T10:16:24Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 90 ms | 2026-12-22T10:17:07Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 682 ms | 2026-12-22T10:16:51Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 681 ms | 2026-12-22T10:13:37Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 561 ms | 2026-12-22T10:17:14Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2026-12-22T10:17:14Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2026-12-22T10:17:26Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2026-12-22T10:17:33Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 137 ms | 2026-12-22T10:17:49Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 114 ms | 2026-12-22T10:17:52Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 181 ms | 2026-12-22T10:17:43Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2026-12-22T10:16:52Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 114 ms | 2026-12-22T10:17:45Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-22T10:13:52Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2026-12-22T10:17:38Z | 720p |
| Farra Play | `VERIFIED_WORKING` | 5 | 200 | 57 ms | 2026-12-22T10:15:15Z |  |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2026-12-22T10:12:47Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:13:30Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-22T10:16:03Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 21 ms | 2026-12-22T10:16:46Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 591 ms | 2026-12-22T10:16:57Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-22T10:16:23Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:09Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2026-12-22T10:15:00Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 131 ms | 2026-12-22T10:16:03Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 83 ms | 2026-12-22T10:16:04Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2026-12-22T10:17:27Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 65 ms | 2026-12-22T10:16:25Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2026-12-22T10:17:20Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 113 ms | 2026-12-22T10:17:07Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 487 ms | 2026-12-22T10:15:08Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 897 ms | 2026-12-22T10:12:49Z |  |
| Fun Vision | `UNAVAILABLE` | 3 | 200 | 601 ms | 2026-12-22T10:16:11Z | variant playlist: HTTP 404 (stream not found) |
| FX 1 | `TIMEOUT` | 2 | – | – | 2026-12-22T10:14:17Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2026-12-22T10:14:17Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2026-12-22T10:15:01Z | 720p |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2026-12-22T10:16:23Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2026-12-22T10:16:04Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2026-12-22T10:17:07Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2026-12-22T10:17:32Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:50Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 580 ms | 2026-12-22T10:13:43Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2026-12-22T10:15:27Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 703 ms | 2026-12-22T10:15:27Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2026-12-22T10:15:44Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 862 ms | 2026-12-22T10:13:20Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 1491 ms | 2026-12-22T10:14:05Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 738 ms | 2026-12-22T10:13:20Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 452 ms | 2026-12-22T10:16:43Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 1000 ms | 2026-12-22T10:13:08Z | 720p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:13:20Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| Harbin Movie Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:16:49Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:12:59Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:47Z | connection error: ConnectError: All connection attempts failed |
| HKTV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:04Z | connection error: ConnectError: All connection attempts failed |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 14048 ms | 2026-12-22T10:14:26Z | 352p |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 1126 ms | 2026-12-22T10:14:26Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1282 ms | 2026-12-22T10:14:26Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:14:27Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1021 ms | 2026-12-22T10:14:27Z | 720p |
| HLDG-DTV | `UNKNOWN` | 2 | 403 | 870 ms | 2026-12-22T10:14:31Z | HTTP 403 forbidden (could be regional limits or access control) |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 1174 ms | 2026-12-22T10:14:32Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 831 ms | 2026-12-22T10:14:32Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1394 ms | 2026-12-22T10:14:33Z |  |
| HOY TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:26Z | connection error: ConnectError: All connection attempts failed |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2026-12-22T10:15:10Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-22T10:13:44Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 684 ms | 2026-12-22T10:13:20Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2026-12-22T10:15:17Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2026-12-22T10:13:26Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 721 ms | 2026-12-22T10:15:52Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1335 ms | 2026-12-22T10:14:06Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2026-12-22T10:13:56Z |  |
| ICONE TV | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2026-12-22T10:12:59Z |  |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:12:52Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-22T10:15:58Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2026-12-22T10:15:45Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 273 ms | 2026-12-22T10:13:56Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2026-12-22T10:15:19Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2026-12-22T10:16:59Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2026-12-22T10:16:27Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-22T10:14:07Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 329 ms | 2026-12-22T10:13:44Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 880 ms | 2026-12-22T10:15:19Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 633 ms | 2026-12-22T10:13:55Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 357 ms | 2026-12-22T10:15:58Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:17:14Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 598 ms | 2026-12-22T10:15:52Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 687 ms | 2026-12-22T10:15:28Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:17:24Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:17:29Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 501 ms | 2026-12-22T10:12:48Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 592 ms | 2026-12-22T10:17:15Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2026-12-22T10:13:28Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 1233 ms | 2026-12-22T10:13:21Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 610 ms | 2026-12-22T10:15:03Z |  |
| Jingmen Comprehensive News Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:13:22Z | connection error: ConnectError: All connection attempts failed |
| Jogja TV | `VERIFIED_WORKING` | 5 | 200 | 1547 ms | 2026-12-22T10:14:01Z |  |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2026-12-22T10:14:19Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 283 ms | 2026-12-22T10:13:23Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 665 ms | 2026-12-22T10:14:21Z |  |
| Kan 11 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:26Z | connection error: ConnectError: All connection attempts failed |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:12:54Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 475 ms | 2026-12-22T10:16:43Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 426 ms | 2026-12-22T10:14:56Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 619 ms | 2026-12-22T10:15:20Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-22T10:15:55Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2026-12-22T10:16:28Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:13:15Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-22T10:16:22Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2026-12-22T10:13:05Z |  |
| Kriti TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:25Z | connection error: ConnectError: All connection attempts failed |
| KTK | `TIMEOUT` | 2 | – | – | 2026-12-22T10:14:36Z | no response within 10s |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 1398 ms | 2026-12-22T10:14:34Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 371 ms | 2026-12-22T10:15:56Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 135 ms | 2026-12-22T10:15:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 662 ms | 2026-12-22T10:16:25Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-22T10:17:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-22T10:17:12Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2026-12-22T10:17:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 10 ms | 2026-12-22T10:17:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 12 ms | 2026-12-22T10:13:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 10 ms | 2026-12-22T10:16:52Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 12 ms | 2026-12-22T10:16:24Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 204 ms | 2026-12-22T10:15:10Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 22 ms | 2026-12-22T10:16:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| Laboral TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:13:06Z | DNS resolution failed for tv.laboralsst.com.br: [Errno -2] Name or service not known |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 245 ms | 2026-12-22T10:16:05Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 1097 ms | 2026-12-22T10:16:09Z | 1080p |
| Larivision TV | `VERIFIED_WORKING` | 5 | 200 | 186 ms | 2026-12-22T10:13:34Z |  |
| Laura Dave Media TV | `VERIFIED_WORKING` | 5 | 200 | 777 ms | 2026-12-22T10:13:15Z | 720p |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 33 ms | 2026-12-22T10:16:05Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `UNAVAILABLE` | 3 | 200 | 33 ms | 2026-12-22T10:13:52Z | connection error: ConnectError |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:36Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 258 ms | 2026-12-22T10:13:56Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 553 ms | 2026-12-22T10:13:10Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 224 ms | 2026-12-22T10:16:05Z | HTTP 404 (stream not found) |
| LIVExLIVE | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:05Z | connection error: ConnectError: All connection attempts failed |
| Love TV | `UNAVAILABLE` | 2 | 404 | 521 ms | 2026-12-22T10:17:24Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 211 ms | 2026-12-22T10:14:45Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2026-12-22T10:16:56Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 138 ms | 2026-12-22T10:17:17Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 19 ms | 2026-12-22T10:17:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-22T10:17:30Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:14:46Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-22T10:16:33Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2026-12-22T10:13:36Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2026-12-22T10:14:46Z | 720p |
| M-Net HD | `UNAVAILABLE` | 2 | 500 | 420 ms | 2026-12-22T10:14:56Z | HTTP 500 (server error) |
| M-Net Info | `UNAVAILABLE` | 2 | 500 | 299 ms | 2026-12-22T10:16:58Z | HTTP 500 (server error) |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 371 ms | 2026-12-22T10:14:57Z | unexpected content type text/html |
| M-Net Sport | `UNAVAILABLE` | 2 | 500 | 420 ms | 2026-12-22T10:17:15Z | HTTP 500 (server error) |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 278 ms | 2026-12-22T10:15:00Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 26 ms | 2026-12-22T10:13:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 24 ms | 2026-12-22T10:13:31Z | HTTP 403 forbidden (could be regional limits or access control) |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2026-12-22T10:12:54Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 64 ms | 2026-12-22T10:16:09Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 434 ms | 2026-12-22T10:13:06Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 602 ms | 2026-12-22T10:15:37Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 243 ms | 2026-12-22T10:16:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 242 ms | 2026-12-22T10:16:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 233 ms | 2026-12-22T10:16:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `UNAVAILABLE` | 2 | 404 | 161 ms | 2026-12-22T10:12:48Z | HTTP 404 (stream not found) |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2026-12-22T10:14:17Z |  |
| Metaleitor TV | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2026-12-22T10:16:48Z |  |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 547 ms | 2026-12-22T10:13:09Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 435 ms | 2026-12-22T10:15:10Z |  |
| Mir Belogorya | `VERIFIED_WORKING` | 5 | 200 | 700 ms | 2026-12-22T10:15:28Z | 1080p |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 1103 ms | 2026-12-22T10:14:58Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 1511 ms | 2026-12-22T10:16:58Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 1407 ms | 2026-12-22T10:17:18Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 1508 ms | 2026-12-22T10:17:33Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2026-12-22T10:15:46Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-22T10:14:50Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-22T10:16:56Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 667 ms | 2026-12-22T10:14:50Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 377 ms | 2026-12-22T10:13:24Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2026-12-22T10:14:49Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 713 ms | 2026-12-22T10:14:00Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 477 ms | 2026-12-22T10:15:39Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2026-12-22T10:14:24Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 283 ms | 2026-12-22T10:16:05Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-22T10:13:56Z | 1080p |
| Nanduti | `UNKNOWN` | 2 | 403 | 70 ms | 2026-12-22T10:15:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2026-12-22T10:15:28Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-22T10:13:48Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 99 ms | 2026-12-22T10:17:29Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2026-12-22T10:15:20Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 161 ms | 2026-12-22T10:16:06Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 209 ms | 2026-12-22T10:17:06Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 165 ms | 2026-12-22T10:17:21Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 967 ms | 2026-12-22T10:16:06Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2026-12-22T10:13:49Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2026-12-22T10:13:31Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:51Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Niedersachsen | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:13Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Schleswig-Holstein | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:23Z | connection error: ConnectError: All connection attempts failed |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-22T10:16:27Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 24 ms | 2026-12-22T10:16:27Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 555 ms | 2026-12-22T10:16:49Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 528 ms | 2026-12-22T10:13:22Z |  |
| Nevskiy | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:17Z | connection error: ConnectError: All connection attempts failed |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 342 ms | 2026-12-22T10:12:47Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 1864 ms | 2026-12-22T10:15:01Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 257 ms | 2026-12-22T10:16:31Z | 720p |
| NickOnline | `INVALID_STREAM` | 3 | 218 | 125 ms | 2026-12-22T10:13:06Z | manifest: body does not start with #EXTM3U |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 1045 ms | 2026-12-22T10:13:50Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2026-12-22T10:16:23Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-22T10:13:02Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 694 ms | 2026-12-22T10:15:22Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 155 ms | 2026-12-22T10:16:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 490 ms | 2026-12-22T10:13:32Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2026-12-22T10:17:05Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 189 ms | 2026-12-22T10:17:20Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 113 ms | 2026-12-22T10:17:28Z |  |
| NTD TV | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-22T10:16:06Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 48 ms | 2026-12-22T10:15:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 25 ms | 2026-12-22T10:17:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 29 ms | 2026-12-22T10:17:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-22T10:17:24Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-22T10:13:47Z | 1080p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2026-12-22T10:13:47Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 1045 ms | 2026-12-22T10:13:33Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 363 ms | 2026-12-22T10:13:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 373 ms | 2026-12-22T10:16:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `UNKNOWN` | 2 | 403 | 1468 ms | 2026-12-22T10:14:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2026-12-22T10:15:10Z | 1080p |
| ONE | `GEO_RESTRICTED` | 2 | 403 | 230 ms | 2026-12-22T10:16:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 154 ms | 2026-12-22T10:17:29Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 958 ms | 2026-12-22T10:15:52Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 673 ms | 2026-12-22T10:12:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 956 ms | 2026-12-22T10:12:45Z | 720p |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 1125 ms | 2026-12-22T10:12:45Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2026-12-22T10:13:10Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 1228 ms | 2026-12-22T10:14:34Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 285 ms | 2026-12-22T10:14:18Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 614 ms | 2026-12-22T10:14:41Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 608 ms | 2026-12-22T10:13:54Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2026-12-22T10:16:06Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-22T10:13:09Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 695 ms | 2026-12-22T10:15:17Z | 1080p |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 628 ms | 2026-12-22T10:16:49Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2026-12-22T10:14:02Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2026-12-22T10:17:27Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 43 ms | 2026-12-22T10:17:33Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2026-12-22T10:17:06Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 18 ms | 2026-12-22T10:17:21Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2026-12-22T10:16:06Z | 720p |
| PBS | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:06Z | connection error: ConnectError: All connection attempts failed |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 672 ms | 2026-12-22T10:14:20Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 645 ms | 2026-12-22T10:16:55Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2026-12-22T10:17:17Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2026-12-22T10:15:52Z | no response within 10s |
| Perviy otdel | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:26Z | connection error: ConnectError: All connection attempts failed |
| Pes | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:31Z | connection error: ConnectError: All connection attempts failed |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 227 ms | 2026-12-22T10:16:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:26Z | connection error: ConnectError: All connection attempts failed |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 197 ms | 2026-12-22T10:12:45Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 772 ms | 2026-12-22T10:13:28Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 1332 ms | 2026-12-22T10:15:47Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 1327 ms | 2026-12-22T10:17:02Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 1211 ms | 2026-12-22T10:17:23Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 1013 ms | 2026-12-22T10:17:34Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 1149 ms | 2026-12-22T10:17:42Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 865 ms | 2026-12-22T10:17:49Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 776 ms | 2026-12-22T10:17:56Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2026-12-22T10:14:21Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-22T10:14:09Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 604 ms | 2026-12-22T10:14:50Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:14:51Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2026-12-22T10:16:36Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2026-12-22T10:17:09Z | 1080p |
| Qatar Television The Holy Quran | `UNAVAILABLE` | 2 | 404 | 244 ms | 2026-12-22T10:17:23Z | HTTP 404 (stream not found) |
| Qmusic | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:04Z | connection error: ConnectError: All connection attempts failed |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2026-12-22T10:14:37Z | no response within 10s |
| QPVN | `VERIFIED_WORKING` | 5 | 200 | 1380 ms | 2026-12-22T10:16:10Z | 1080p |
| QTV Gambia | `TIMEOUT` | 2 | – | – | 2026-12-22T10:13:54Z | no response within 10s |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 136 ms | 2026-12-22T10:15:36Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-22T10:17:28Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2026-12-22T10:15:04Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2026-12-22T10:13:57Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 273 ms | 2026-12-22T10:14:20Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 675 ms | 2026-12-22T10:13:11Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 544 ms | 2026-12-22T10:15:05Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-22T10:15:14Z | 1080p |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 158 ms | 2026-12-22T10:17:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 185 ms | 2026-12-22T10:17:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 148 ms | 2026-12-22T10:14:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 348 ms | 2026-12-22T10:14:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 163 ms | 2026-12-22T10:17:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 143 ms | 2026-12-22T10:16:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 128 ms | 2026-12-22T10:17:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 14 ms | 2026-12-22T10:16:29Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 128 ms | 2026-12-22T10:17:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 131 ms | 2026-12-22T10:17:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 139 ms | 2026-12-22T10:17:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 140 ms | 2026-12-22T10:17:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 135 ms | 2026-12-22T10:17:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:14:00Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2026-12-22T10:16:06Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 232 ms | 2026-12-22T10:16:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 232 ms | 2026-12-22T10:16:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `VERIFIED_WORKING` | 5 | 200 | 1041 ms | 2026-12-22T10:15:29Z | 576p |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 268 ms | 2026-12-22T10:16:07Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2026-12-22T10:15:20Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 24 ms | 2026-12-22T10:12:45Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 837 ms | 2026-12-22T10:16:22Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 909 ms | 2026-12-22T10:13:54Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 16 ms | 2026-12-22T10:17:32Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 515 ms | 2026-12-22T10:17:37Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 711 ms | 2026-12-22T10:16:26Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 110 ms | 2026-12-22T10:16:26Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2026-12-22T10:14:47Z | 1080p |
| RTL Tele Letzebuerg | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:14:47Z | connection error: ConnectError: All connection attempts failed |
| RTL Web Radio TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:14:48Z | connection error: ConnectError: All connection attempts failed |
| RTL Zwee | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:56Z | connection error: ConnectError: All connection attempts failed |
| RTM+ | `TIMEOUT` | 2 | – | – | 2026-12-22T10:13:28Z | no response within 10s |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 530 ms | 2026-12-22T10:12:55Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 1034 ms | 2026-12-22T10:12:55Z | 480p |
| RTRS plus | `VERIFIED_WORKING` | 5 | 200 | 650 ms | 2026-12-22T10:12:53Z | 720p |
| RTRS TV | `UNAVAILABLE` | 2 | 404 | 425 ms | 2026-12-22T10:12:53Z | HTTP 404 (stream not found) |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 92 ms | 2026-12-22T10:15:05Z | 1080p |
| RTV Noord | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:34Z | connection error: ConnectError: All connection attempts failed |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 998 ms | 2026-12-22T10:15:22Z |  |
| RTV Utrecht | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:35Z | connection error: ConnectError: All connection attempts failed |
| RTV Zenica | `UNAVAILABLE` | 2 | 404 | 547 ms | 2026-12-22T10:12:53Z | HTTP 404 (stream not found) |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 657 ms | 2026-12-22T10:15:29Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:14:12Z | connection error: ConnectError: All connection attempts failed |
| S4C | `GEO_RESTRICTED` | 2 | 403 | 68 ms | 2026-12-22T10:16:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 892 ms | 2026-12-22T10:14:02Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 1318 ms | 2026-12-22T10:15:31Z | 1080p |
| Samarra TV | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2026-12-22T10:14:14Z | 576p |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 1172 ms | 2026-12-22T10:16:27Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 964 ms | 2026-12-22T10:17:09Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 220 ms | 2026-12-22T10:13:09Z |  |
| Señal Colombia | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:18Z | connection error: ConnectError: All connection attempts failed |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-22T10:16:30Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 903 ms | 2026-12-22T10:15:20Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 630 ms | 2026-12-22T10:12:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 168 ms | 2026-12-22T10:16:07Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:12:45Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2026-12-22T10:14:14Z | 1080p |
| Shandong TV Life Channel | `GEO_RESTRICTED` | 2 | 403 | 6 ms | 2026-12-22T10:13:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shandong TV Qilu Channel | `GEO_RESTRICTED` | 2 | 403 | 5 ms | 2026-12-22T10:16:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-22T10:15:31Z | 1080p |
| Shef | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:36Z | connection error: ConnectError: All connection attempts failed |
| Sheffield Live TV | `UNAVAILABLE` | 2 | 404 | 354 ms | 2026-12-22T10:15:58Z | HTTP 404 (stream not found) |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2026-12-22T10:13:57Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 232 ms | 2026-12-22T10:12:52Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 665 ms | 2026-12-22T10:13:28Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 895 ms | 2026-12-22T10:15:53Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 826 ms | 2026-12-22T10:16:50Z |  |
| Skoraya pomoshch | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:39Z | connection error: ConnectError: All connection attempts failed |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2026-12-22T10:12:45Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2026-12-22T10:12:45Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 76 ms | 2026-12-22T10:15:50Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 1187 ms | 2026-12-22T10:14:18Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 68 ms | 2026-12-22T10:13:12Z |  |
| SolTV | `UNAVAILABLE` | 2 | 404 | 314 ms | 2026-12-22T10:13:54Z | HTTP 404 (stream not found) |
| Sonovision | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2026-12-22T10:13:36Z | 614p |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 43 ms | 2026-12-22T10:17:36Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:47Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNKNOWN` | 2 | 403 | 12 ms | 2026-12-22T10:16:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| Star Channel International | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:25Z | connection error: ConnectError: All connection attempts failed |
| Stingray Classica | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:13:09Z | connection error: ConnectError: All connection attempts failed |
| Stingray DJAZZ | `VERIFIED_WORKING` | 5 | 200 | 24 ms | 2026-12-22T10:16:48Z | 1080p |
| Stingray Everything '80s | `VERIFIED_WORKING` | 5 | 200 | 50 ms | 2026-12-22T10:17:12Z | 1080p |
| Stingray Hit List | `VERIFIED_WORKING` | 5 | 200 | 38 ms | 2026-12-22T10:17:24Z | 1080p |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2026-12-22T10:17:29Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2026-12-22T10:17:35Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2026-12-22T10:17:39Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 41 ms | 2026-12-22T10:17:41Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 41 ms | 2026-12-22T10:17:44Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2026-12-22T10:17:47Z | 1080p |
| Stingray The Spa | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:51Z | connection error: ConnectError: All connection attempts failed |
| Stingray Today's K-Pop | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:52Z | connection error: ConnectError: All connection attempts failed |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1366 ms | 2026-12-22T10:15:38Z | 1080p |
| Streekstad Central | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:06Z | connection error: ConnectError: All connection attempts failed |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2026-12-22T10:17:13Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 686 ms | 2026-12-22T10:16:48Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 21 ms | 2026-12-22T10:16:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-22T10:17:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 15 ms | 2026-12-22T10:17:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:12:50Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV Australian | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:48Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV European | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:10Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 237 ms | 2026-12-22T10:16:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 240 ms | 2026-12-22T10:16:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 28 ms | 2026-12-22T10:17:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 640 ms | 2026-12-22T10:12:48Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 258 ms | 2026-12-22T10:16:20Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 1207 ms | 2026-12-22T10:14:44Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 4542 ms | 2026-12-22T10:16:09Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2026-12-22T10:16:53Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 463 ms | 2026-12-22T10:17:15Z | 720p |
| TBCN | `UNKNOWN` | 2 | 403 | 16 ms | 2026-12-22T10:16:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 1209 ms | 2026-12-22T10:14:36Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2026-12-22T10:15:23Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2026-12-22T10:16:59Z | no response within 10s |
| TDM Information | `TIMEOUT` | 2 | – | – | 2026-12-22T10:17:27Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2026-12-22T10:18:37Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2026-12-22T10:17:50Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2026-12-22T10:18:13Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2026-12-22T10:13:47Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2026-12-22T10:15:21Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 611 ms | 2026-12-22T10:15:21Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2026-12-22T10:13:57Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2026-12-22T10:17:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:13:52Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 606 ms | 2026-12-22T10:15:53Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:10Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 14 ms | 2026-12-22T10:16:24Z | HTTP 400 |
| TeleMia Extra | `UNAVAILABLE` | 2 | 404 | 422 ms | 2026-12-22T10:16:55Z | HTTP 404 (stream not found) |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2026-12-22T10:14:21Z |  |
| Telemotril | `UNAVAILABLE` | 2 | 404 | 320 ms | 2026-12-22T10:13:48Z | HTTP 404 (stream not found) |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 885 ms | 2026-12-22T10:14:21Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 90 ms | 2026-12-22T10:16:08Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2026-12-22T10:12:53Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2026-12-22T10:15:14Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 592 ms | 2026-12-22T10:15:22Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 443 ms | 2026-12-22T10:14:53Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:14:21Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2026-12-22T10:15:47Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 1554 ms | 2026-12-22T10:16:10Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 1315 ms | 2026-12-22T10:15:38Z | 1080p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2026-12-22T10:17:10Z | 1080p |
| Thendral TV | `UNAVAILABLE` | 2 | 404 | 666 ms | 2026-12-22T10:14:09Z | HTTP 404 (stream not found) |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 615 ms | 2026-12-22T10:14:01Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 181 ms | 2026-12-22T10:13:48Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 366 ms | 2026-12-22T10:17:06Z | HTTP 401 (authentication required) |
| TJK TV | `VERIFIED_WORKING` | 5 | 200 | 6813 ms | 2026-12-22T10:15:48Z | 1080p |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 179 ms | 2026-12-22T10:13:54Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2026-12-22T10:16:56Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 28 ms | 2026-12-22T10:17:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 696 ms | 2026-12-22T10:15:39Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2026-12-22T10:14:57Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 681 ms | 2026-12-22T10:16:55Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2026-12-22T10:15:11Z | 1080p |
| TRT 1 | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2026-12-22T10:16:40Z | 1440p |
| TRT 2 | `UNAVAILABLE` | 4 | 200 | 436 ms | 2026-12-22T10:16:43Z | segment: HTTP 404 (stream not found) |
| TRT Arabi | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:42Z | connection error: ConnectError: All connection attempts failed |
| TRT Avaz | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:43Z | connection error: ConnectError: All connection attempts failed |
| TRT Belgesel | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:42Z | connection error: ConnectError: All connection attempts failed |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2026-12-22T10:16:41Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 691 ms | 2026-12-22T10:16:43Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 662 ms | 2026-12-22T10:16:44Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `VERIFIED_WORKING` | 5 | 200 | 237 ms | 2026-12-22T10:16:44Z | 720p |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-22T10:16:41Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-22T10:16:44Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2026-12-22T10:16:42Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2026-12-22T10:16:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2026-12-22T10:16:45Z | 1440p |
| TRT World | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2026-12-22T10:16:40Z | 1440p |
| TSV | `UNKNOWN` | 2 | 403 | 390 ms | 2026-12-22T10:14:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-22T10:15:49Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-22T10:13:34Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-22T10:16:11Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 33 ms | 2026-12-22T10:15:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:13:06Z | no response within 10s |
| TV Câmara | `VERIFIED_WORKING` | 5 | 200 | 922 ms | 2026-12-22T10:16:12Z | 1080p |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 551 ms | 2026-12-22T10:13:36Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 582 ms | 2026-12-22T10:13:06Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2026-12-22T10:15:49Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2026-12-22T10:15:23Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 1048 ms | 2026-12-22T10:13:36Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-22T10:15:36Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 739 ms | 2026-12-22T10:14:59Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 611 ms | 2026-12-22T10:15:24Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 523 ms | 2026-12-22T10:15:31Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 190 ms | 2026-12-22T10:15:07Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 723 ms | 2026-12-22T10:13:12Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2026-12-22T10:12:54Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 614 ms | 2026-12-22T10:16:12Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:12:49Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 331 ms | 2026-12-22T10:15:34Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2026-12-22T10:16:29Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 27 ms | 2026-12-22T10:16:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 56 ms | 2026-12-22T10:13:53Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 28 ms | 2026-12-22T10:16:52Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 16 ms | 2026-12-22T10:17:13Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 32 ms | 2026-12-22T10:17:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 35 ms | 2026-12-22T10:17:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2026-12-22T10:17:32Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 748 ms | 2026-12-22T10:15:54Z | HTTP 404 (stream not found) |
| TVC Benin | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2026-12-22T10:12:59Z | 720p |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 313 ms | 2026-12-22T10:16:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 286 ms | 2026-12-22T10:17:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 309 ms | 2026-12-22T10:17:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2026-12-22T10:16:34Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-22T10:16:52Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 293 ms | 2026-12-22T10:17:14Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 695 ms | 2026-12-22T10:17:37Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 281 ms | 2026-12-22T10:17:24Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 973 ms | 2026-12-22T10:16:15Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2026-12-22T10:17:29Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2026-12-22T10:15:15Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-22T10:15:15Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 1581 ms | 2026-12-22T10:14:02Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 229 ms | 2026-12-22T10:13:06Z |  |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 1176 ms | 2026-12-22T10:15:00Z |  |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2026-12-22T10:16:52Z | 720p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 215 ms | 2026-12-22T10:16:36Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2026-12-22T10:16:37Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 216 ms | 2026-12-22T10:16:37Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 202 ms | 2026-12-22T10:16:39Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2026-12-22T10:16:39Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-22T10:16:38Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2026-12-22T10:16:38Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2026-12-22T10:16:33Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 211 ms | 2026-12-22T10:16:40Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 205 ms | 2026-12-22T10:16:40Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-22T10:16:26Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 532 ms | 2026-12-22T10:17:09Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 174 ms | 2026-12-22T10:15:07Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 335 ms | 2026-12-22T10:16:58Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 393 ms | 2026-12-22T10:17:16Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `UNKNOWN` | 4 | 200 | 194 ms | 2026-12-22T10:17:25Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 306 ms | 2026-12-22T10:17:32Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 329 ms | 2026-12-22T10:17:37Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 393 ms | 2026-12-22T10:17:41Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 143 ms | 2026-12-22T10:17:43Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 289 ms | 2026-12-22T10:17:45Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2026-12-22T10:15:08Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 475 ms | 2026-12-22T10:17:48Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 322 ms | 2026-12-22T10:17:51Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-22T10:13:13Z |  |
| Ulytau | `TIMEOUT` | 2 | – | – | 2026-12-22T10:14:38Z | no response within 10s |
| Uni TV | `UNKNOWN` | 2 | 403 | 93 ms | 2026-12-22T10:14:58Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2026-12-22T10:16:30Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:00Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 878 ms | 2026-12-22T10:15:33Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2026-12-22T10:14:55Z | 1080p |
| UTV | `TIMEOUT` | 2 | – | – | 2026-12-22T10:13:36Z | no response within 10s |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 583 ms | 2026-12-22T10:13:37Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-22T10:16:51Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2026-12-22T10:17:14Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2026-12-22T10:17:26Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2026-12-22T10:13:48Z |  |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 688 ms | 2026-12-22T10:14:49Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2026-12-22T10:14:19Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 970 ms | 2026-12-22T10:14:10Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:33Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 448 ms | 2026-12-22T10:14:55Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2026-12-22T10:16:25Z | 720p |
| VSCTV | `UNKNOWN` | 2 | 403 | 17 ms | 2026-12-22T10:16:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 597 ms | 2026-12-22T10:15:08Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 653 ms | 2026-12-22T10:13:14Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 882 ms | 2026-12-22T10:14:10Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 243 ms | 2026-12-22T10:16:08Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2026-12-22T10:16:22Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:16:08Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 68 ms | 2026-12-22T10:17:18Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 68 ms | 2026-12-22T10:17:27Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2026-12-22T10:17:04Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 187 ms | 2026-12-22T10:17:33Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 21 ms | 2026-12-22T10:16:46Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 401 ms | 2026-12-22T10:16:09Z | unsafe URL in manifest: port 3594 not allowed |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2026-12-22T10:12:47Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2026-12-22T10:17:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2026-12-22T10:16:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 42 ms | 2026-12-22T10:17:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 373 ms | 2026-12-22T10:13:34Z | 720p |
| YourTime TV | `INVALID_STREAM` | 3 | 200 | 283 ms | 2026-12-22T10:14:18Z | unexpected content type text/html |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-22T10:17:41Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 225 ms | 2026-12-22T10:17:44Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:15:54Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2026-12-22T10:15:49Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 1314 ms | 2026-12-22T10:14:10Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 1158 ms | 2026-12-22T10:16:54Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 963 ms | 2026-12-22T10:17:17Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 226 ms | 2026-12-22T10:16:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `GEO_RESTRICTED` | 2 | 403 | 233 ms | 2026-12-22T10:16:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 231 ms | 2026-12-22T10:16:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `UNAVAILABLE` | 2 | – | – | 2026-12-22T10:17:55Z | connection error: ConnectError: All connection attempts failed |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 396 ms | 2026-12-22T10:15:08Z | HTTP 404 (stream not found) |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 966 ms | 2026-12-22T10:17:31Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2026-12-22T10:14:59Z |  |

## Changes since the previous run

Compared with the run at 2026-12-22T08:08:38Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 4 |
| Newly quarantined | 3 |
| Restored (verified again after quarantine) | 1 |
| Removed from publication | 0 |

Published 662 · verified playlist 571 · quarantined 184 · pending authorization 5 · integrity OK. Details: `reports/changes.md`.

Tiers: official 662 (571 verified) · community 4061 verified / 450 untested · free VOD 10067 items.

**Needs attention:**

- 3 channel(s) newly quarantined (failing repeatedly)
