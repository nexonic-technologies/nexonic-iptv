# Verification report

- Run: `run-20261220T070632Z`
- Started: 2026-12-20T07:06:32Z (UTC) · Finished: 2026-12-20T07:14:56Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 862

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 2 |
| `GEO_RESTRICTED` | 64 |
| `INVALID_STREAM` | 15 |
| `TIMEOUT` | 39 |
| `UNAVAILABLE` | 165 |
| `UNKNOWN` | 45 |
| `VERIFIED_WORKING` | 532 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:08:48Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-20T07:07:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 7 ms | 2026-12-20T07:07:21Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 10 ms | 2026-12-20T07:10:10Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2026-12-20T07:07:54Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-20T07:07:21Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2026-12-20T07:08:58Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2026-12-20T07:09:24Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2026-12-20T07:10:24Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 306 ms | 2026-12-20T07:10:40Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 104 ms | 2026-12-20T07:10:44Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-20T07:10:48Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-20T07:10:54Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 105 ms | 2026-12-20T07:10:57Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-20T07:11:01Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-20T07:11:05Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-20T07:11:09Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 212 ms | 2026-12-20T07:09:45Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 9 ms | 2026-12-20T07:09:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2026-12-20T07:10:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-20T07:10:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 859 ms | 2026-12-20T07:09:45Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 10 ms | 2026-12-20T07:10:26Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 275 ms | 2026-12-20T07:09:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 263 ms | 2026-12-20T07:07:33Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 264 ms | 2026-12-20T07:07:33Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-20T07:09:10Z |  |
| 5 minut tishiny | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:48Z | connection error: ConnectError: All connection attempts failed |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 250 ms | 2026-12-20T07:06:52Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2026-12-20T07:08:50Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2026-12-20T07:07:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-20T07:08:30Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:06:32Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 13 ms | 2026-12-20T07:07:42Z |  |
| Abai TV | `UNKNOWN` | 4 | 200 | 516 ms | 2026-12-20T07:09:53Z | request budget exhausted |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2026-12-20T07:06:32Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 170 ms | 2026-12-20T07:10:07Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 777 ms | 2026-12-20T07:08:05Z |  |
| ACN TV | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2026-12-20T07:06:58Z |  |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 213 ms | 2026-12-20T07:09:20Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:50Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-20T07:09:21Z |  |
| Afontovo | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:50Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-20T07:11:14Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2026-12-20T07:11:18Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2026-12-20T07:08:21Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2026-12-20T07:07:34Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-20T07:06:32Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2026-12-20T07:10:29Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2026-12-20T07:10:42Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2026-12-20T07:10:07Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 250 ms | 2026-12-20T07:09:57Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2026-12-20T07:09:56Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2026-12-20T07:09:57Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 429 ms | 2026-12-20T07:08:40Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 233 ms | 2026-12-20T07:07:43Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2026-12-20T07:07:51Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2026-12-20T07:06:33Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2026-12-20T07:07:21Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:10:20Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 485 ms | 2026-12-20T07:06:34Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:09:50Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `UNAVAILABLE` | 4 | 200 | 16 ms | 2026-12-20T07:08:35Z | connection error: ConnectError |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 1041 ms | 2026-12-20T07:09:21Z | 404p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 263 ms | 2026-12-20T07:07:34Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2026-12-20T07:08:50Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-20T07:10:20Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 274 ms | 2026-12-20T07:10:36Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2026-12-20T07:10:47Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-20T07:10:54Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2026-12-20T07:10:58Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2026-12-20T07:11:01Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-20T07:11:04Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2026-12-20T07:11:08Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 427 ms | 2026-12-20T07:11:38Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2026-12-20T07:11:56Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 383 ms | 2026-12-20T07:12:20Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 528 ms | 2026-12-20T07:12:24Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 594 ms | 2026-12-20T07:12:33Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2026-12-20T07:12:49Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 462 ms | 2026-12-20T07:12:53Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2026-12-20T07:12:58Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2026-12-20T07:13:02Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 572 ms | 2026-12-20T07:13:13Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 1093 ms | 2026-12-20T07:13:38Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 1867 ms | 2026-12-20T07:13:30Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 841 ms | 2026-12-20T07:13:45Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 840 ms | 2026-12-20T07:13:56Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 849 ms | 2026-12-20T07:14:03Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 859 ms | 2026-12-20T07:14:10Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 933 ms | 2026-12-20T07:14:19Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2026-12-20T07:14:26Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2026-12-20T07:14:37Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2026-12-20T07:14:46Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 393 ms | 2026-12-20T07:14:56Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:03Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:09:46Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 241 ms | 2026-12-20T07:07:12Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 741 ms | 2026-12-20T07:08:03Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 707 ms | 2026-12-20T07:09:52Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 284 ms | 2026-12-20T07:09:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 362 ms | 2026-12-20T07:10:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:09:00Z | no response within 10s |
| Asharq News | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:59Z | connection error: ConnectError: All connection attempts failed |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:08:17Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2026-12-20T07:08:50Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2026-12-20T07:10:20Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 183 ms | 2026-12-20T07:09:16Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-20T07:07:22Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2026-12-20T07:09:25Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 76 ms | 2026-12-20T07:08:38Z | 720p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2026-12-20T07:09:57Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-20T07:10:27Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:40Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2026-12-20T07:10:14Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 22 ms | 2026-12-20T07:07:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 243 ms | 2026-12-20T07:07:55Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 264 ms | 2026-12-20T07:07:55Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 264 ms | 2026-12-20T07:09:25Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2026-12-20T07:06:49Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 1044 ms | 2026-12-20T07:06:59Z |  |
| Bailen TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:07:23Z | connection error: ConnectError: All connection attempts failed |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 244 ms | 2026-12-20T07:06:37Z | 1080p |
| Balabol | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:20Z | connection error: ConnectError: All connection attempts failed |
| Balapan | `UNKNOWN` | 4 | 200 | 519 ms | 2026-12-20T07:09:53Z | request budget exhausted |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-20T07:06:39Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2026-12-20T07:08:41Z |  |
| BATV Government TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:22Z | connection error: ConnectError: All connection attempts failed |
| BATV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:25Z | connection error: ConnectError: All connection attempts failed |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2026-12-20T07:09:20Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 374 ms | 2026-12-20T07:08:30Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2026-12-20T07:06:42Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2026-12-20T07:08:38Z | 450p |
| BIG Civic Channel | `VERIFIED_WORKING` | 5 | 200 | 160 ms | 2026-12-20T07:09:25Z | 1080p |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 559 ms | 2026-12-20T07:09:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 551 ms | 2026-12-20T07:10:26Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:07:42Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Kids | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:10:13Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Lifestyle | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:10:31Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2026-12-20T07:09:17Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 27 ms | 2026-12-20T07:09:26Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2026-12-20T07:10:05Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 977 ms | 2026-12-20T07:09:34Z |  |
| Bonce TV | `VERIFIED_WORKING` | 5 | 200 | 91 ms | 2026-12-20T07:07:09Z | 480p |
| Botflix News Network | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:26Z | connection error: ConnectError: All connection attempts failed |
| Botflix Radioo | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:23Z | connection error: ConnectError: All connection attempts failed |
| Botflix TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:35Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:10Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen Süd | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:30Z | connection error: ConnectError: All connection attempts failed |
| BTB Info | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:38Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| BTB | `INVALID_STREAM` | 3 | 200 | 362 ms | 2026-12-20T07:08:38Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 232 ms | 2026-12-20T07:07:07Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:06:53Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-20T07:07:25Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-20T07:08:21Z | 720p |
| BX Arts | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:28Z | connection error: ConnectError: All connection attempts failed |
| BX Culture | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:05Z | connection error: ConnectError: All connection attempts failed |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 753 ms | 2026-12-20T07:09:33Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 53 ms | 2026-12-20T07:08:29Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 8 ms | 2026-12-20T07:10:56Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2026-12-20T07:06:34Z |  |
| Canal 5 TV Max | `UNAVAILABLE` | 2 | 404 | 25 ms | 2026-12-20T07:08:40Z | HTTP 404 (stream not found) |
| Canal 51 | `UNKNOWN` | 2 | 403 | 51 ms | 2026-12-20T07:07:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2026-12-20T07:07:25Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:08:30Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2026-12-20T07:07:17Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:07:08Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2026-12-20T07:06:46Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 65 ms | 2026-12-20T07:09:33Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2026-12-20T07:08:26Z | no response within 10s |
| Canal Once | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:55Z | connection error: ConnectError: All connection attempts failed |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 334 ms | 2026-12-20T07:07:25Z | 360p |
| Canal Pulpo TV | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2026-12-20T07:06:34Z |  |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2026-12-20T07:06:46Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:07:59Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2026-12-20T07:09:55Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 203 ms | 2026-12-20T07:09:26Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 10 ms | 2026-12-20T07:10:07Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 102 ms | 2026-12-20T07:09:27Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2026-12-20T07:07:00Z | 600p |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 79 ms | 2026-12-20T07:10:10Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 254 ms | 2026-12-20T07:09:22Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2026-12-20T07:10:09Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2026-12-20T07:07:00Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 242 ms | 2026-12-20T07:07:01Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 569 ms | 2026-12-20T07:07:01Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 490 ms | 2026-12-20T07:07:02Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2026-12-20T07:07:02Z |  |
| Chamber TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:54Z | connection error: ConnectError: All connection attempts failed |
| Channel 7 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:02Z | connection error: ConnectError: All connection attempts failed |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2026-12-20T07:07:51Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 867 ms | 2026-12-20T07:07:43Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2026-12-20T07:10:06Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 579 ms | 2026-12-20T07:09:02Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:03Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 292 ms | 2026-12-20T07:09:11Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:10:14Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 55 ms | 2026-12-20T07:06:45Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 397 ms | 2026-12-20T07:06:47Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:27Z | connection error: ConnectError: All connection attempts failed |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 337 ms | 2026-12-20T07:06:40Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2026-12-20T07:07:41Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 38 ms | 2026-12-20T07:06:49Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2026-12-20T07:10:08Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2026-12-20T07:10:29Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 81 ms | 2026-12-20T07:10:41Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-20T07:10:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 278 ms | 2026-12-20T07:07:26Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-20T07:10:07Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 16 ms | 2026-12-20T07:09:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2026-12-20T07:10:06Z | 1080p |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 416 ms | 2026-12-20T07:10:11Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 423 ms | 2026-12-20T07:10:32Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 310 ms | 2026-12-20T07:10:43Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 355 ms | 2026-12-20T07:10:50Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 109 ms | 2026-12-20T07:10:55Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 330 ms | 2026-12-20T07:08:24Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:40Z | connection error: ConnectError: All connection attempts failed |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 39 ms | 2026-12-20T07:09:27Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2026-12-20T07:10:24Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 49 ms | 2026-12-20T07:10:37Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:06:36Z | connection error: ConnectError: All connection attempts failed |
| CTB Perth Movies Channel | `TIMEOUT` | 2 | – | – | 2026-12-20T07:06:37Z | no response within 10s |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2026-12-20T07:06:45Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2026-12-20T07:06:42Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 71 ms | 2026-12-20T07:09:00Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 254 ms | 2026-12-20T07:08:51Z |  |
| Das Erste | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:42Z | connection error: ConnectError: All connection attempts failed |
| DASDING 90.8 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:07:14Z | connection error: ConnectError: All connection attempts failed |
| DBS TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:16Z | connection error: ConnectError: All connection attempts failed |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 29 ms | 2026-12-20T07:09:27Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 25 ms | 2026-12-20T07:10:23Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 999 ms | 2026-12-20T07:07:42Z |  |
| Detroit Channel 10 | `VERIFIED_WORKING` | 5 | 200 | 109 ms | 2026-12-20T07:09:28Z | 720p |
| Detroit Channel 21 | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-20T07:10:24Z | 720p |
| Detroit Channel 22 | `VERIFIED_WORKING` | 5 | 200 | 77 ms | 2026-12-20T07:10:37Z | 720p |
| Detroit Channel 68 | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2026-12-20T07:10:44Z | 720p |
| Digital Channel | `TIMEOUT` | 2 | – | – | 2026-12-20T07:06:44Z | no response within 10s |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2026-12-20T07:10:36Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 29 ms | 2026-12-20T07:10:44Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-20T07:09:03Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 789 ms | 2026-12-20T07:10:20Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-20T07:10:39Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 779 ms | 2026-12-20T07:10:51Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2026-12-20T07:10:59Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 786 ms | 2026-12-20T07:11:07Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2026-12-20T07:11:16Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 789 ms | 2026-12-20T07:11:24Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2026-12-20T07:11:33Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 790 ms | 2026-12-20T07:11:42Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-20T07:11:50Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 785 ms | 2026-12-20T07:11:59Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-20T07:12:07Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 799 ms | 2026-12-20T07:12:15Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2026-12-20T07:12:24Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1061 ms | 2026-12-20T07:07:03Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2026-12-20T07:08:42Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 85 ms | 2026-12-20T07:06:50Z | 1080p |
| DR1 | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-20T07:09:44Z | 1080p |
| DT Play | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2026-12-20T07:06:45Z |  |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 429 ms | 2026-12-20T07:08:38Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2026-12-20T07:09:22Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 705 ms | 2026-12-20T07:08:26Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2026-12-20T07:09:41Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2026-12-20T07:09:41Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2026-12-20T07:09:41Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 730 ms | 2026-12-20T07:08:03Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 746 ms | 2026-12-20T07:10:15Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 722 ms | 2026-12-20T07:08:05Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 722 ms | 2026-12-20T07:10:16Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 735 ms | 2026-12-20T07:11:02Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 718 ms | 2026-12-20T07:10:36Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 725 ms | 2026-12-20T07:10:54Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 741 ms | 2026-12-20T07:10:46Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 386 ms | 2026-12-20T07:08:35Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2026-12-20T07:09:11Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2026-12-20T07:09:11Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 148 ms | 2026-12-20T07:10:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2026-12-20T07:07:18Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2026-12-20T07:07:26Z | 1080p |
| eldo.TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:17Z | connection error: ConnectError: All connection attempts failed |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2026-12-20T07:07:11Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2026-12-20T07:09:36Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-20T07:09:08Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2026-12-20T07:08:43Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 53 ms | 2026-12-20T07:10:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2026-12-20T07:09:46Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 88 ms | 2026-12-20T07:10:27Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 496 ms | 2026-12-20T07:10:11Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2026-12-20T07:07:21Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 502 ms | 2026-12-20T07:10:32Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2026-12-20T07:10:32Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2026-12-20T07:10:43Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-20T07:10:50Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2026-12-20T07:11:05Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2026-12-20T07:11:09Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 109 ms | 2026-12-20T07:10:59Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2026-12-20T07:10:12Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 114 ms | 2026-12-20T07:11:02Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-20T07:07:36Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2026-12-20T07:10:55Z | 720p |
| Farra Play | `UNAVAILABLE` | 2 | 404 | 27 ms | 2026-12-20T07:08:41Z | HTTP 404 (stream not found) |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-20T07:06:33Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:14Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2026-12-20T07:09:28Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2026-12-20T07:10:06Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 320 ms | 2026-12-20T07:10:17Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 81 ms | 2026-12-20T07:09:44Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:36Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 275 ms | 2026-12-20T07:08:28Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2026-12-20T07:09:28Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 155 ms | 2026-12-20T07:09:28Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 114 ms | 2026-12-20T07:10:44Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 37 ms | 2026-12-20T07:09:47Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2026-12-20T07:10:38Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2026-12-20T07:10:26Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 344 ms | 2026-12-20T07:08:35Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-20T07:06:35Z |  |
| Fun Vision | `UNAVAILABLE` | 3 | 200 | 444 ms | 2026-12-20T07:09:34Z | variant playlist: HTTP 404 (stream not found) |
| FX 1 | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:56Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-20T07:07:57Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 273 ms | 2026-12-20T07:08:29Z | 720p |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2026-12-20T07:09:44Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2026-12-20T07:09:28Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2026-12-20T07:10:26Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2026-12-20T07:10:51Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:17Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-20T07:07:27Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2026-12-20T07:08:51Z | no response within 10s |
| Govorit Moskva | `TIMEOUT` | 4 | 206 | 459 ms | 2026-12-20T07:08:51Z | timed out after manifest was fetched |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-20T07:09:12Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 886 ms | 2026-12-20T07:07:03Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 645 ms | 2026-12-20T07:07:44Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2026-12-20T07:10:03Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 1070 ms | 2026-12-20T07:06:51Z | 720p |
| Harbin Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1000 ms | 2026-12-20T07:07:04Z |  |
| Harbin Movie Channel | `VERIFIED_WORKING` | 5 | 200 | 1016 ms | 2026-12-20T07:10:10Z |  |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:06:44Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:06Z | connection error: ConnectError: All connection attempts failed |
| HKTV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:29Z | connection error: ConnectError: All connection attempts failed |
| HLAJ-DTV | `UNAVAILABLE` | 2 | 404 | 1018 ms | 2026-12-20T07:08:05Z | HTTP 404 (stream not found) |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 1060 ms | 2026-12-20T07:08:05Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1065 ms | 2026-12-20T07:08:05Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:08:06Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 890 ms | 2026-12-20T07:08:06Z | 720p |
| HLDG-DTV | `UNKNOWN` | 2 | 403 | 566 ms | 2026-12-20T07:08:06Z | HTTP 403 forbidden (could be regional limits or access control) |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 1063 ms | 2026-12-20T07:08:07Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 857 ms | 2026-12-20T07:08:10Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 862 ms | 2026-12-20T07:08:11Z |  |
| HOY TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:48Z | connection error: ConnectError: All connection attempts failed |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2026-12-20T07:08:36Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 257 ms | 2026-12-20T07:07:27Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 484 ms | 2026-12-20T07:07:04Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2026-12-20T07:08:43Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-20T07:07:10Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 361 ms | 2026-12-20T07:09:18Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1080 ms | 2026-12-20T07:07:46Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2026-12-20T07:07:38Z |  |
| ICONE TV | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2026-12-20T07:06:44Z |  |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:06:37Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2026-12-20T07:09:22Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-20T07:09:13Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2026-12-20T07:07:38Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 254 ms | 2026-12-20T07:08:43Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2026-12-20T07:10:19Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 929 ms | 2026-12-20T07:09:49Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 22 ms | 2026-12-20T07:07:46Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-20T07:07:29Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2026-12-20T07:08:44Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2026-12-20T07:07:37Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 247 ms | 2026-12-20T07:09:23Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:10:32Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `UNAVAILABLE` | 2 | 404 | 500 ms | 2026-12-20T07:09:18Z | HTTP 404 (stream not found) |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-20T07:08:52Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:10:41Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:10:45Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-20T07:06:34Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 327 ms | 2026-12-20T07:10:32Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-20T07:07:11Z |  |
| Jiangsu Public & News Channel | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:05Z | no response within 10s |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2026-12-20T07:08:31Z |  |
| Jingmen Comprehensive News Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:07:05Z | connection error: ConnectError: All connection attempts failed |
| Jogja TV | `VERIFIED_WORKING` | 5 | 200 | 976 ms | 2026-12-20T07:07:42Z |  |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-20T07:07:59Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 286 ms | 2026-12-20T07:07:08Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2026-12-20T07:08:01Z |  |
| Kan 11 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:49Z | connection error: ConnectError: All connection attempts failed |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:06:40Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 265 ms | 2026-12-20T07:10:03Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 325 ms | 2026-12-20T07:08:25Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 348 ms | 2026-12-20T07:08:44Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2026-12-20T07:09:20Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2026-12-20T07:09:50Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:06:58Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2026-12-20T07:09:43Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 25 ms | 2026-12-20T07:06:47Z |  |
| Kriti TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:47Z | connection error: ConnectError: All connection attempts failed |
| KTK | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:12Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 968 ms | 2026-12-20T07:08:11Z | 1080p |
| KTV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:21Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 45 ms | 2026-12-20T07:09:13Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-20T07:09:46Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-20T07:10:53Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-20T07:10:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 9 ms | 2026-12-20T07:10:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 9 ms | 2026-12-20T07:10:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 7 ms | 2026-12-20T07:07:30Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 8 ms | 2026-12-20T07:10:11Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 10 ms | 2026-12-20T07:09:46Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 67 ms | 2026-12-20T07:08:36Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-20T07:10:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| Laboral TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:06:47Z | DNS resolution failed for tv.laboralsst.com.br: [Errno -2] Name or service not known |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 165 ms | 2026-12-20T07:09:29Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 725 ms | 2026-12-20T07:09:33Z | 1080p |
| Larivision TV | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2026-12-20T07:07:19Z |  |
| Laura Dave Media TV | `UNAVAILABLE` | 4 | 200 | 246 ms | 2026-12-20T07:06:59Z | segment: HTTP 404 (stream not found) |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 33 ms | 2026-12-20T07:09:29Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `UNAVAILABLE` | 3 | 200 | 11 ms | 2026-12-20T07:07:36Z | connection error: ConnectError |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:09:00Z | DNS resolution failed for streaming.asamblea.gob.sv: [Errno -3] Temporary failure in name  |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2026-12-20T07:07:39Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2026-12-20T07:06:53Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 184 ms | 2026-12-20T07:09:30Z | HTTP 404 (stream not found) |
| LIVExLIVE | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:30Z | connection error: ConnectError: All connection attempts failed |
| Love TV | `UNAVAILABLE` | 2 | 404 | 349 ms | 2026-12-20T07:10:43Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 15 ms | 2026-12-20T07:08:17Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2026-12-20T07:10:16Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2026-12-20T07:10:34Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 7 ms | 2026-12-20T07:10:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 195 ms | 2026-12-20T07:10:47Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:08:17Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2026-12-20T07:09:54Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 389 ms | 2026-12-20T07:07:19Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2026-12-20T07:08:19Z | 720p |
| M-Net HD | `INVALID_STREAM` | 3 | 200 | 288 ms | 2026-12-20T07:08:26Z | unexpected content type text/html |
| M-Net Info | `INVALID_STREAM` | 3 | 200 | 288 ms | 2026-12-20T07:10:18Z | unexpected content type text/html |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 269 ms | 2026-12-20T07:08:26Z | unexpected content type text/html |
| M-Net Sport | `INVALID_STREAM` | 3 | 200 | 268 ms | 2026-12-20T07:10:32Z | unexpected content type text/html |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-20T07:08:27Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-20T07:07:30Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-20T07:07:15Z | HTTP 403 forbidden (could be regional limits or access control) |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 282 ms | 2026-12-20T07:06:39Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 13 ms | 2026-12-20T07:09:33Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 229 ms | 2026-12-20T07:06:47Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2026-12-20T07:09:04Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 280 ms | 2026-12-20T07:09:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 278 ms | 2026-12-20T07:09:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 280 ms | 2026-12-20T07:09:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `UNAVAILABLE` | 2 | 404 | 21 ms | 2026-12-20T07:06:35Z | HTTP 404 (stream not found) |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 263 ms | 2026-12-20T07:07:57Z |  |
| Metaleitor TV | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2026-12-20T07:10:08Z |  |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2026-12-20T07:06:52Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2026-12-20T07:08:36Z |  |
| Mir Belogorya | `TIMEOUT` | 4 | 200 | 263 ms | 2026-12-20T07:08:52Z | timed out after manifest was fetched |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 753 ms | 2026-12-20T07:08:26Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 680 ms | 2026-12-20T07:10:18Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2026-12-20T07:10:36Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 697 ms | 2026-12-20T07:10:46Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-20T07:09:13Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2026-12-20T07:08:21Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2026-12-20T07:10:18Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 429 ms | 2026-12-20T07:08:21Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 342 ms | 2026-12-20T07:07:08Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 260 ms | 2026-12-20T07:08:21Z |  |
| Mora-Net TV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:42Z | no response within 10s |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2026-12-20T07:09:10Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 768 ms | 2026-12-20T07:08:04Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 268 ms | 2026-12-20T07:09:30Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2026-12-20T07:07:38Z | 1080p |
| Nanduti | `UNKNOWN` | 2 | 403 | 72 ms | 2026-12-20T07:08:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 260 ms | 2026-12-20T07:08:53Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 427 ms | 2026-12-20T07:07:32Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2026-12-20T07:10:47Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 324 ms | 2026-12-20T07:08:45Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 151 ms | 2026-12-20T07:09:30Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2026-12-20T07:10:25Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 15 ms | 2026-12-20T07:10:39Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2026-12-20T07:09:30Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-20T07:07:33Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 342 ms | 2026-12-20T07:07:15Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:10Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Niedersachsen | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:31Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Schleswig-Holstein | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:41Z | connection error: ConnectError: All connection attempts failed |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2026-12-20T07:09:49Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 973 ms | 2026-12-20T07:09:49Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2026-12-20T07:10:09Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2026-12-20T07:07:06Z |  |
| Nevskiy | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:35Z | connection error: ConnectError: All connection attempts failed |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2026-12-20T07:06:33Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-20T07:08:29Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 14 ms | 2026-12-20T07:09:52Z | 720p |
| NickOnline | `INVALID_STREAM` | 3 | 218 | 119 ms | 2026-12-20T07:06:47Z | manifest: body does not start with #EXTM3U |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 602 ms | 2026-12-20T07:07:33Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 325 ms | 2026-12-20T07:09:44Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 192 ms | 2026-12-20T07:06:46Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 441 ms | 2026-12-20T07:08:47Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 65 ms | 2026-12-20T07:09:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:15Z | no response within 10s |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2026-12-20T07:10:25Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 129 ms | 2026-12-20T07:10:38Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 99 ms | 2026-12-20T07:10:44Z |  |
| NTD TV | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2026-12-20T07:09:30Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-20T07:09:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-20T07:10:35Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 21 ms | 2026-12-20T07:10:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 34 ms | 2026-12-20T07:10:43Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-20T07:07:30Z | 1080p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-20T07:07:30Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 587 ms | 2026-12-20T07:07:16Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 352 ms | 2026-12-20T07:07:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 351 ms | 2026-12-20T07:10:10Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 1147 ms | 2026-12-20T07:07:48Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2026-12-20T07:08:36Z | 1080p |
| ONE | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:44Z | connection error: ConnectError: All connection attempts failed |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 30 ms | 2026-12-20T07:10:45Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 241 ms | 2026-12-20T07:09:19Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 596 ms | 2026-12-20T07:06:32Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2026-12-20T07:06:32Z |  |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 443 ms | 2026-12-20T07:06:32Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2026-12-20T07:06:53Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-20T07:08:12Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 260 ms | 2026-12-20T07:07:58Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2026-12-20T07:08:16Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 584 ms | 2026-12-20T07:07:36Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2026-12-20T07:09:30Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 52 ms | 2026-12-20T07:06:51Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 501 ms | 2026-12-20T07:08:41Z | 1080p |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 319 ms | 2026-12-20T07:10:09Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-20T07:07:42Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 37 ms | 2026-12-20T07:10:46Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2026-12-20T07:10:52Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2026-12-20T07:10:25Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2026-12-20T07:10:39Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 13 ms | 2026-12-20T07:09:31Z | 720p |
| PBS | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:30Z | connection error: ConnectError: All connection attempts failed |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 387 ms | 2026-12-20T07:07:59Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 393 ms | 2026-12-20T07:10:14Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 309 ms | 2026-12-20T07:10:33Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2026-12-20T07:09:19Z | no response within 10s |
| Perviy otdel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:43Z | connection error: ConnectError: All connection attempts failed |
| Pes | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:48Z | connection error: ConnectError: All connection attempts failed |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 275 ms | 2026-12-20T07:09:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:43Z | connection error: ConnectError: All connection attempts failed |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 105 ms | 2026-12-20T07:06:32Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 645 ms | 2026-12-20T07:07:12Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 861 ms | 2026-12-20T07:09:14Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 849 ms | 2026-12-20T07:10:21Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 849 ms | 2026-12-20T07:10:38Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 858 ms | 2026-12-20T07:10:47Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 832 ms | 2026-12-20T07:10:54Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 824 ms | 2026-12-20T07:11:00Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 827 ms | 2026-12-20T07:11:06Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-20T07:08:01Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-20T07:07:49Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2026-12-20T07:08:21Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:22Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2026-12-20T07:09:57Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2026-12-20T07:10:28Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2026-12-20T07:10:40Z |  |
| Qmusic | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:31Z | connection error: ConnectError: All connection attempts failed |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2026-12-20T07:08:14Z | no response within 10s |
| QPVN | `VERIFIED_WORKING` | 5 | 200 | 841 ms | 2026-12-20T07:09:33Z | 1080p |
| QTV Gambia | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:37Z | no response within 10s |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 137 ms | 2026-12-20T07:09:01Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 7 ms | 2026-12-20T07:10:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2026-12-20T07:08:32Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 162 ms | 2026-12-20T07:07:39Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 345 ms | 2026-12-20T07:08:00Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 521 ms | 2026-12-20T07:06:53Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2026-12-20T07:08:32Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2026-12-20T07:08:39Z | 1080p |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 133 ms | 2026-12-20T07:10:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 207 ms | 2026-12-20T07:10:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 221 ms | 2026-12-20T07:08:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 429 ms | 2026-12-20T07:08:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 177 ms | 2026-12-20T07:10:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 175 ms | 2026-12-20T07:10:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 197 ms | 2026-12-20T07:10:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 9 ms | 2026-12-20T07:09:50Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 128 ms | 2026-12-20T07:10:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 129 ms | 2026-12-20T07:10:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 137 ms | 2026-12-20T07:10:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 144 ms | 2026-12-20T07:10:32Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 132 ms | 2026-12-20T07:10:55Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:42Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-20T07:09:31Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 282 ms | 2026-12-20T07:09:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 305 ms | 2026-12-20T07:09:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `TIMEOUT` | 4 | 200 | 464 ms | 2026-12-20T07:08:53Z | timed out after manifest was fetched |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2026-12-20T07:09:31Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-20T07:08:45Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 38 ms | 2026-12-20T07:06:32Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2026-12-20T07:09:43Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 650 ms | 2026-12-20T07:07:37Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 11 ms | 2026-12-20T07:10:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 317 ms | 2026-12-20T07:10:53Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `UNKNOWN` | 2 | 403 | 118 ms | 2026-12-20T07:09:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 48 ms | 2026-12-20T07:09:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2026-12-20T07:08:19Z | 1080p |
| RTL Tele Letzebuerg | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:20Z | connection error: ConnectError: All connection attempts failed |
| RTL Web Radio TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:20Z | connection error: ConnectError: All connection attempts failed |
| RTL Zwee | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:16Z | connection error: ConnectError: All connection attempts failed |
| RTM+ | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:12Z | no response within 10s |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2026-12-20T07:06:41Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2026-12-20T07:06:41Z | 480p |
| RTRS plus | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2026-12-20T07:06:38Z | 720p |
| RTRS TV | `VERIFIED_WORKING` | 5 | 200 | 319 ms | 2026-12-20T07:06:38Z |  |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 88 ms | 2026-12-20T07:08:33Z | 1080p |
| RTV Noord | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:56Z | connection error: ConnectError: All connection attempts failed |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-20T07:08:47Z |  |
| RTV Utrecht | `VERIFIED_WORKING` | 5 | 200 | 85 ms | 2026-12-20T07:09:56Z | 1080p |
| RTV Zenica | `UNAVAILABLE` | 2 | 404 | 299 ms | 2026-12-20T07:06:39Z | HTTP 404 (stream not found) |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 381 ms | 2026-12-20T07:08:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2026-12-20T07:07:51Z | 1080p |
| S4C | `UNAVAILABLE` | 3 | 200 | 378 ms | 2026-12-20T07:10:04Z | variant playlist: HTTP 404 (stream not found) |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 907 ms | 2026-12-20T07:07:42Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2026-12-20T07:08:54Z | 1080p |
| Samarra TV | `INVALID_STREAM` | 3 | 200 | 108 ms | 2026-12-20T07:07:53Z | unexpected content type text/html |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 922 ms | 2026-12-20T07:09:49Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 905 ms | 2026-12-20T07:10:27Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 128 ms | 2026-12-20T07:06:51Z |  |
| Señal Colombia | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:40Z | connection error: ConnectError: All connection attempts failed |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-20T07:09:50Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-20T07:08:45Z |  |
| ServusTV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:06:32Z | connection error: ConnectError: All connection attempts failed |
| SGTV | `UNAVAILABLE` | 2 | 404 | 137 ms | 2026-12-20T07:09:31Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:06:32Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2026-12-20T07:07:53Z | 1080p |
| Shandong TV Life Channel | `GEO_RESTRICTED` | 2 | 403 | 5 ms | 2026-12-20T07:07:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shandong TV Qilu Channel | `GEO_RESTRICTED` | 2 | 403 | 5 ms | 2026-12-20T07:10:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2026-12-20T07:08:54Z | 1080p |
| Shef | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:53Z | connection error: ConnectError: All connection attempts failed |
| Sheffield Live TV | `UNAVAILABLE` | 2 | 404 | 257 ms | 2026-12-20T07:09:24Z | HTTP 404 (stream not found) |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-20T07:07:39Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2026-12-20T07:06:38Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 566 ms | 2026-12-20T07:07:11Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 668 ms | 2026-12-20T07:09:19Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 577 ms | 2026-12-20T07:10:09Z |  |
| Skoraya pomoshch | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:55Z | connection error: ConnectError: All connection attempts failed |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2026-12-20T07:06:32Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2026-12-20T07:06:32Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-20T07:09:17Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 691 ms | 2026-12-20T07:07:58Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 270 ms | 2026-12-20T07:06:54Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2026-12-20T07:07:37Z |  |
| Sonovision | `UNAVAILABLE` | 2 | 404 | 274 ms | 2026-12-20T07:07:20Z | HTTP 404 (stream not found) |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2026-12-20T07:10:52Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:14Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `VERIFIED_WORKING` | 5 | 200 | 15 ms | 2026-12-20T07:10:06Z |  |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2026-12-20T07:09:48Z |  |
| Stingray Classica | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:06:52Z | connection error: ConnectError: All connection attempts failed |
| Stingray DJAZZ | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:08Z | connection error: ConnectError: All connection attempts failed |
| Stingray Everything '80s | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:28Z | connection error: ConnectError: All connection attempts failed |
| Stingray Hit List | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:40Z | connection error: ConnectError: All connection attempts failed |
| Stingray Holidayscapes | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:45Z | connection error: ConnectError: All connection attempts failed |
| Stingray Karaoke | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:49Z | connection error: ConnectError: All connection attempts failed |
| Stingray Naturescape | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:53Z | connection error: ConnectError: All connection attempts failed |
| Stingray Nothin' But 90s | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:56Z | connection error: ConnectError: All connection attempts failed |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 12 ms | 2026-12-20T07:10:57Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 44 ms | 2026-12-20T07:11:01Z | 1080p |
| Stingray The Spa | `VERIFIED_WORKING` | 5 | 200 | 11 ms | 2026-12-20T07:11:04Z | 1080p |
| Stingray Today's K-Pop | `VERIFIED_WORKING` | 5 | 200 | 9 ms | 2026-12-20T07:11:07Z | 1080p |
| STOU Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:04Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Streekstad Central | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:33Z | connection error: ConnectError: All connection attempts failed |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2026-12-20T07:10:31Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 537 ms | 2026-12-20T07:10:08Z |  |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-20T07:10:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2026-12-20T07:10:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-20T07:10:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:06:36Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV Australian | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:08Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV European | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:28Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 280 ms | 2026-12-20T07:09:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 277 ms | 2026-12-20T07:09:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-20T07:10:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 638 ms | 2026-12-20T07:06:35Z |  |
| tagesschau24 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:41Z | connection error: ConnectError: All connection attempts failed |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-20T07:08:17Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2026-12-20T07:09:33Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2026-12-20T07:10:13Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 232 ms | 2026-12-20T07:10:32Z | 720p |
| TBCN | `INVALID_STREAM` | 3 | 200 | 168 ms | 2026-12-20T07:09:31Z | manifest: body does not start with #EXTM3U |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 635 ms | 2026-12-20T07:08:12Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-20T07:08:47Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2026-12-20T07:10:19Z | no response within 10s |
| TDM Information | `TIMEOUT` | 2 | – | – | 2026-12-20T07:10:44Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2026-12-20T07:11:49Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2026-12-20T07:11:05Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2026-12-20T07:11:27Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 242 ms | 2026-12-20T07:07:30Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2026-12-20T07:08:46Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-20T07:08:47Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2026-12-20T07:07:39Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-20T07:10:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:07:36Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2026-12-20T07:09:20Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:37Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 11 ms | 2026-12-20T07:09:46Z | HTTP 400 |
| TeleMia Extra | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2026-12-20T07:10:14Z |  |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2026-12-20T07:08:00Z |  |
| Telemotril | `UNAVAILABLE` | 2 | 404 | 440 ms | 2026-12-20T07:07:31Z | HTTP 404 (stream not found) |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 719 ms | 2026-12-20T07:08:01Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 49 ms | 2026-12-20T07:09:31Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2026-12-20T07:06:39Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-20T07:08:39Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 260 ms | 2026-12-20T07:08:47Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 395 ms | 2026-12-20T07:08:22Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:08:01Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 407 ms | 2026-12-20T07:09:15Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 889 ms | 2026-12-20T07:09:34Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 742 ms | 2026-12-20T07:09:04Z | 1080p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2026-12-20T07:10:28Z | 1080p |
| Thendral TV | `UNAVAILABLE` | 2 | 404 | 623 ms | 2026-12-20T07:07:49Z | HTTP 404 (stream not found) |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 452 ms | 2026-12-20T07:07:42Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2026-12-20T07:07:32Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 259 ms | 2026-12-20T07:10:24Z | HTTP 401 (authentication required) |
| TJK TV | `VERIFIED_WORKING` | 5 | 200 | 704 ms | 2026-12-20T07:09:15Z | 1080p |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 113 ms | 2026-12-20T07:07:37Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-20T07:10:17Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-20T07:10:32Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2026-12-20T07:09:06Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2026-12-20T07:08:26Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 657 ms | 2026-12-20T07:10:15Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 257 ms | 2026-12-20T07:08:37Z | 1080p |
| TRT 1 | `UNAVAILABLE` | 4 | 200 | 360 ms | 2026-12-20T07:10:01Z | segment: HTTP 404 (stream not found) |
| TRT 2 | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-20T07:10:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Arabi | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:02Z | connection error: ConnectError: All connection attempts failed |
| TRT Avaz | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:03Z | connection error: ConnectError: All connection attempts failed |
| TRT Belgesel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:02Z | connection error: ConnectError: All connection attempts failed |
| TRT Çocuk | `UNKNOWN` | 2 | 403 | 15 ms | 2026-12-20T07:10:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 1309 ms | 2026-12-20T07:10:03Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 998 ms | 2026-12-20T07:10:03Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:10:03Z | connection error: ConnectError: All connection attempts failed |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 441 ms | 2026-12-20T07:10:01Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 374 ms | 2026-12-20T07:10:04Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2026-12-20T07:10:02Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-20T07:10:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2026-12-20T07:10:04Z | 1440p |
| TRT World | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-20T07:10:00Z | 1440p |
| TSV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:08:23Z | no response within 10s |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-20T07:09:15Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-20T07:07:16Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2026-12-20T07:09:35Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 27 ms | 2026-12-20T07:08:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:06:48Z | no response within 10s |
| TV Câmara | `TIMEOUT` | 2 | – | – | 2026-12-20T07:09:35Z | no response within 10s |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 329 ms | 2026-12-20T07:07:20Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2026-12-20T07:06:48Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 384 ms | 2026-12-20T07:09:16Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2026-12-20T07:08:48Z | 1080p |
| TV Legislativa | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:07:20Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2026-12-20T07:09:00Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 734 ms | 2026-12-20T07:08:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 563 ms | 2026-12-20T07:08:48Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 228 ms | 2026-12-20T07:08:55Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 165 ms | 2026-12-20T07:08:34Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-20T07:06:56Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2026-12-20T07:06:41Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2026-12-20T07:09:35Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:06:35Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2026-12-20T07:08:58Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2026-12-20T07:09:50Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-20T07:09:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 15 ms | 2026-12-20T07:07:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 17 ms | 2026-12-20T07:10:12Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 15 ms | 2026-12-20T07:10:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2026-12-20T07:10:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 5 ms | 2026-12-20T07:10:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 504 ms | 2026-12-20T07:10:49Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 483 ms | 2026-12-20T07:09:20Z | HTTP 404 (stream not found) |
| TVC Benin | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2026-12-20T07:06:44Z | 720p |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 283 ms | 2026-12-20T07:09:55Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 292 ms | 2026-12-20T07:10:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 307 ms | 2026-12-20T07:10:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2026-12-20T07:09:55Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-20T07:10:11Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 103 ms | 2026-12-20T07:10:31Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 1406 ms | 2026-12-20T07:10:54Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 278 ms | 2026-12-20T07:10:42Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 715 ms | 2026-12-20T07:09:37Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2026-12-20T07:10:47Z |  |
| TVK SMNT | `TIMEOUT` | 2 | – | – | 2026-12-20T07:08:39Z | no response within 10s |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 362 ms | 2026-12-20T07:08:40Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 735 ms | 2026-12-20T07:07:42Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 12 ms | 2026-12-20T07:06:48Z |  |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 800 ms | 2026-12-20T07:08:28Z |  |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2026-12-20T07:10:12Z | 1440p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 188 ms | 2026-12-20T07:09:58Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 8 ms | 2026-12-20T07:09:58Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 190 ms | 2026-12-20T07:09:59Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 217 ms | 2026-12-20T07:10:00Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2026-12-20T07:10:00Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-20T07:09:59Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2026-12-20T07:10:00Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-20T07:09:55Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 176 ms | 2026-12-20T07:10:00Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 275 ms | 2026-12-20T07:10:00Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2026-12-20T07:09:49Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 494 ms | 2026-12-20T07:10:27Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 58 ms | 2026-12-20T07:08:34Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 333 ms | 2026-12-20T07:10:18Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 118 ms | 2026-12-20T07:10:34Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `UNKNOWN` | 4 | 200 | 161 ms | 2026-12-20T07:10:43Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 253 ms | 2026-12-20T07:10:48Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 270 ms | 2026-12-20T07:10:53Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 320 ms | 2026-12-20T07:10:56Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 124 ms | 2026-12-20T07:10:58Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 279 ms | 2026-12-20T07:11:00Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2026-12-20T07:08:34Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 407 ms | 2026-12-20T07:11:03Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 275 ms | 2026-12-20T07:11:05Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-20T07:06:58Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 640 ms | 2026-12-20T07:08:15Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 45 ms | 2026-12-20T07:08:26Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 150 ms | 2026-12-20T07:09:51Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:27Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 813 ms | 2026-12-20T07:08:57Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2026-12-20T07:08:23Z | 1080p |
| UTV | `TIMEOUT` | 2 | – | – | 2026-12-20T07:07:20Z | no response within 10s |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-20T07:07:21Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-20T07:10:10Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-20T07:10:31Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2026-12-20T07:10:43Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2026-12-20T07:07:32Z |  |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 441 ms | 2026-12-20T07:08:20Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 456 ms | 2026-12-20T07:07:59Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 624 ms | 2026-12-20T07:07:50Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:08:57Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2026-12-20T07:08:23Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 775 ms | 2026-12-20T07:09:48Z | 720p |
| VSCTV | `INVALID_STREAM` | 3 | 200 | 124 ms | 2026-12-20T07:09:31Z | manifest: body does not start with #EXTM3U |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 665 ms | 2026-12-20T07:08:35Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-20T07:06:58Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-20T07:07:50Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2026-12-20T07:09:32Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2026-12-20T07:09:43Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:32Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2026-12-20T07:10:36Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2026-12-20T07:10:44Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2026-12-20T07:10:23Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 73 ms | 2026-12-20T07:10:50Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 49 ms | 2026-12-20T07:10:05Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 70 ms | 2026-12-20T07:09:32Z | unexpected content type text/html |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2026-12-20T07:06:33Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-20T07:10:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 21 ms | 2026-12-20T07:09:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2026-12-20T07:10:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 338 ms | 2026-12-20T07:07:16Z | 720p |
| YourTime TV | `INVALID_STREAM` | 3 | 200 | 353 ms | 2026-12-20T07:07:59Z | unexpected content type text/html |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 146 ms | 2026-12-20T07:10:56Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2026-12-20T07:10:59Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:20Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2026-12-20T07:09:16Z | 1080p |
| ZB Cartoon | `UNAVAILABLE` | 2 | 404 | 976 ms | 2026-12-20T07:07:50Z | HTTP 404 (stream not found) |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 1014 ms | 2026-12-20T07:10:13Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 971 ms | 2026-12-20T07:10:35Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 278 ms | 2026-12-20T07:09:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:09:42Z | connection error: ConnectError: All connection attempts failed |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 273 ms | 2026-12-20T07:09:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `UNAVAILABLE` | 2 | – | – | 2026-12-20T07:11:10Z | connection error: ConnectError: All connection attempts failed |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 310 ms | 2026-12-20T07:08:35Z | HTTP 404 (stream not found) |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 977 ms | 2026-12-20T07:10:48Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 194 ms | 2026-12-20T07:08:27Z |  |

## Changes since the previous run

Compared with the run at 2026-12-19T22:16:49Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 1 |
| New channels published | 1 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 17 |
| Newly quarantined | 11 |
| Restored (verified again after quarantine) | 2 |
| Removed from publication | 3 |

Published 678 · verified playlist 572 · quarantined 186 · pending authorization 5 · integrity OK. Details: `reports/changes.md`.

Tiers: official 678 (572 verified) · community 4002 verified / 414 untested · free VOD 9613 items.

**Needs attention:**

- 11 channel(s) newly quarantined (failing repeatedly)
