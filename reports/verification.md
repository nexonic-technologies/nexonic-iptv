# Verification report

- Run: `run-20270101T110331Z`
- Started: 2027-01-01T11:03:31Z (UTC) · Finished: 2027-01-01T11:13:49Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 873

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 3 |
| `GEO_RESTRICTED` | 69 |
| `INVALID_STREAM` | 14 |
| `TIMEOUT` | 31 |
| `UNAVAILABLE` | 95 |
| `UNKNOWN` | 58 |
| `VERIFIED_WORKING` | 603 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:06:07Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2027-01-01T11:05:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 10 ms | 2027-01-01T11:04:23Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 8 ms | 2027-01-01T11:07:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2027-01-01T11:04:59Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2027-01-01T11:04:23Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 291 ms | 2027-01-01T11:06:19Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 1311 ms | 2027-01-01T11:06:44Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 700 ms | 2027-01-01T11:07:55Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 1435 ms | 2027-01-01T11:08:17Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 574 ms | 2027-01-01T11:08:27Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2027-01-01T11:08:34Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 182 ms | 2027-01-01T11:08:39Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2027-01-01T11:08:43Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2027-01-01T11:08:49Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 499 ms | 2027-01-01T11:08:57Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 268 ms | 2027-01-01T11:09:02Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 14 ms | 2027-01-01T11:07:06Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2027-01-01T11:07:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 264 ms | 2027-01-01T11:08:13Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 237 ms | 2027-01-01T11:08:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2027-01-01T11:07:07Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 12 ms | 2027-01-01T11:07:58Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 227 ms | 2027-01-01T11:07:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 331 ms | 2027-01-01T11:04:33Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2027-01-01T11:04:33Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2027-01-01T11:06:25Z |  |
| 5 minut tishiny | `VERIFIED_WORKING` | 5 | 200 | 966 ms | 2027-01-01T11:06:07Z | 720p |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 278 ms | 2027-01-01T11:03:53Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 897 ms | 2027-01-01T11:06:08Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2027-01-01T11:04:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 277 ms | 2027-01-01T11:05:44Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:03:31Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2027-01-01T11:04:47Z |  |
| Abai TV | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2027-01-01T11:07:16Z | 1080p |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2027-01-01T11:03:31Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 30 ms | 2027-01-01T11:07:33Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 1097 ms | 2027-01-01T11:05:10Z |  |
| ACN TV | `INVALID_STREAM` | 4 | 200 | 160 ms | 2027-01-01T11:03:59Z | segment bytes are not a recognised media container |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 265 ms | 2027-01-01T11:06:39Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:04:55Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2027-01-01T11:06:41Z |  |
| Afontovo | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:06:09Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2027-01-01T11:08:55Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2027-01-01T11:09:00Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2027-01-01T11:05:32Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2027-01-01T11:04:33Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 121 ms | 2027-01-01T11:03:31Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 105 ms | 2027-01-01T11:08:01Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2027-01-01T11:08:18Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2027-01-01T11:07:33Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2027-01-01T11:07:19Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 64 ms | 2027-01-01T11:07:19Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 245 ms | 2027-01-01T11:07:20Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 414 ms | 2027-01-01T11:05:56Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 473 ms | 2027-01-01T11:04:47Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2027-01-01T11:04:55Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2027-01-01T11:03:32Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2027-01-01T11:04:23Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:07:49Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:03:33Z | connection error: ConnectError: All connection attempts failed |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:07:13Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `VERIFIED_WORKING` | 5 | 200 | 77 ms | 2027-01-01T11:05:50Z | 720p |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 1045 ms | 2027-01-01T11:06:41Z | 404p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2027-01-01T11:04:34Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2027-01-01T11:06:09Z |  |
| ANTENNA 70s Movies | `UNAVAILABLE` | 2 | 503 | 392 ms | 2027-01-01T11:07:50Z | HTTP 503 (server error) |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2027-01-01T11:08:24Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 243 ms | 2027-01-01T11:08:46Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 602 ms | 2027-01-01T11:08:59Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2027-01-01T11:09:33Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2027-01-01T11:09:36Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 347 ms | 2027-01-01T11:09:40Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2027-01-01T11:10:02Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-01T11:10:25Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 345 ms | 2027-01-01T11:10:29Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2027-01-01T11:10:40Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2027-01-01T11:10:48Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2027-01-01T11:11:01Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2027-01-01T11:11:05Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2027-01-01T11:11:08Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 347 ms | 2027-01-01T11:11:18Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 258 ms | 2027-01-01T11:11:21Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2027-01-01T11:11:25Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2027-01-01T11:12:01Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 496 ms | 2027-01-01T11:11:40Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 345 ms | 2027-01-01T11:12:07Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2027-01-01T11:12:11Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2027-01-01T11:12:35Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2027-01-01T11:12:43Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2027-01-01T11:12:48Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2027-01-01T11:13:29Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 683 ms | 2027-01-01T11:13:34Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 583 ms | 2027-01-01T11:13:37Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 615 ms | 2027-01-01T11:13:49Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:05:07Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:07:07Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 285 ms | 2027-01-01T11:04:15Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 770 ms | 2027-01-01T11:05:08Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 246 ms | 2027-01-01T11:07:14Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 230 ms | 2027-01-01T11:07:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 328 ms | 2027-01-01T11:07:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:06:20Z | no response within 10s |
| Asharq News | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2027-01-01T11:06:19Z | 1080p |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:05:27Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 617 ms | 2027-01-01T11:06:10Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2027-01-01T11:07:49Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2027-01-01T11:06:33Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 324 ms | 2027-01-01T11:04:23Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2027-01-01T11:06:45Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2027-01-01T11:05:53Z | 480p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 377 ms | 2027-01-01T11:07:21Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 693 ms | 2027-01-01T11:08:00Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:04:42Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2027-01-01T11:07:41Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 22 ms | 2027-01-01T11:04:11Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2027-01-01T11:05:00Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2027-01-01T11:05:01Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2027-01-01T11:06:45Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 91 ms | 2027-01-01T11:03:50Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 1362 ms | 2027-01-01T11:04:00Z |  |
| Bailen TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:04:24Z | no response within 10s |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 245 ms | 2027-01-01T11:03:37Z | 1080p |
| Balabol | `VERIFIED_WORKING` | 5 | 200 | 945 ms | 2027-01-01T11:07:49Z | 720p |
| Balapan | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2027-01-01T11:07:16Z | 1080p |
| Balastan | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2027-01-01T11:05:07Z |  |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2027-01-01T11:03:40Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 650 ms | 2027-01-01T11:05:59Z |  |
| BATV Government TV | `UNKNOWN` | 2 | 403 | 11 ms | 2027-01-01T11:07:51Z | HTTP 403 forbidden (could be regional limits or access control) |
| BATV | `UNKNOWN` | 2 | 403 | 12 ms | 2027-01-01T11:06:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2027-01-01T11:06:39Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2027-01-01T11:05:45Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 624 ms | 2027-01-01T11:03:42Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 714 ms | 2027-01-01T11:05:53Z | 450p |
| BIG Civic Channel | `UNKNOWN` | 2 | 403 | 13 ms | 2027-01-01T11:06:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 524 ms | 2027-01-01T11:06:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 523 ms | 2027-01-01T11:07:57Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `INVALID_STREAM` | 3 | 200 | 242 ms | 2027-01-01T11:04:45Z | unexpected content type text/html |
| Biznet Kids | `INVALID_STREAM` | 3 | 200 | 248 ms | 2027-01-01T11:07:40Z | unexpected content type text/html |
| Biznet Lifestyle | `INVALID_STREAM` | 3 | 200 | 222 ms | 2027-01-01T11:08:06Z | unexpected content type text/html |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2027-01-01T11:06:33Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 28 ms | 2027-01-01T11:06:45Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2027-01-01T11:07:31Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1096 ms | 2027-01-01T11:06:55Z |  |
| Bonce TV | `UNAVAILABLE` | 2 | 404 | 77 ms | 2027-01-01T11:04:12Z | HTTP 404 (stream not found) |
| Botflix Kids | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2027-01-01T11:08:40Z | 1080p |
| Botflix News Network | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2027-01-01T11:08:36Z | 1080p |
| Botflix Radioo | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T11:08:03Z | 1080p |
| Botflix TV | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2027-01-01T11:07:33Z | 1080p |
| BR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 252 ms | 2027-01-01T11:07:36Z | 1080p |
| BR Fernsehen Süd | `VERIFIED_WORKING` | 5 | 200 | 253 ms | 2027-01-01T11:08:06Z | 1080p |
| BTB Info | `TIMEOUT` | 2 | – | – | 2027-01-01T11:05:54Z | no response within 10s |
| BTB | `INVALID_STREAM` | 3 | 200 | 357 ms | 2027-01-01T11:05:53Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 220 ms | 2027-01-01T11:04:11Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:03:54Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 668 ms | 2027-01-01T11:04:25Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2027-01-01T11:05:32Z | 720p |
| BX Arts | `UNKNOWN` | 2 | 403 | 12 ms | 2027-01-01T11:08:01Z | HTTP 403 forbidden (could be regional limits or access control) |
| BX Culture | `UNKNOWN` | 2 | 403 | 14 ms | 2027-01-01T11:07:31Z | HTTP 403 forbidden (could be regional limits or access control) |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 912 ms | 2027-01-01T11:06:54Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 56 ms | 2027-01-01T11:05:43Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 10 ms | 2027-01-01T11:08:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 533 ms | 2027-01-01T11:03:34Z |  |
| Canal 32 | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2027-01-01T11:04:35Z | 1080p |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 161 ms | 2027-01-01T11:05:58Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 59 ms | 2027-01-01T11:04:39Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 920 ms | 2027-01-01T11:04:26Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:05:44Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2027-01-01T11:04:20Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:04:12Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2027-01-01T11:03:46Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-01T11:06:53Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2027-01-01T11:05:40Z | no response within 10s |
| Canal Once | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2027-01-01T11:07:18Z | 1080p |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 105 ms | 2027-01-01T11:04:27Z | 360p |
| Canal Pulpo TV | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2027-01-01T11:03:34Z |  |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2027-01-01T11:03:46Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:05:04Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2027-01-01T11:07:18Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 234 ms | 2027-01-01T11:06:45Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 10 ms | 2027-01-01T11:07:33Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 43 ms | 2027-01-01T11:06:46Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2027-01-01T11:04:00Z | 600p |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 194 ms | 2027-01-01T11:07:35Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 238 ms | 2027-01-01T11:06:41Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2027-01-01T11:07:34Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2027-01-01T11:04:01Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2027-01-01T11:04:01Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2027-01-01T11:04:02Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 24 ms | 2027-01-01T11:04:03Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2027-01-01T11:04:03Z |  |
| Chamber TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:07:17Z | no response within 10s |
| Channel 7 | `GEO_RESTRICTED` | 2 | 403 | 16 ms | 2027-01-01T11:06:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2027-01-01T11:04:56Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 844 ms | 2027-01-01T11:04:48Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2027-01-01T11:07:32Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 3046 ms | 2027-01-01T11:06:22Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2027-01-01T11:04:04Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2027-01-01T11:06:25Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:07:41Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 60 ms | 2027-01-01T11:03:45Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 310 ms | 2027-01-01T11:03:46Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNKNOWN` | 2 | 403 | 16 ms | 2027-01-01T11:06:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-01T11:03:40Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2027-01-01T11:04:43Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 37 ms | 2027-01-01T11:03:50Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2027-01-01T11:07:34Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-01T11:08:01Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2027-01-01T11:08:18Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2027-01-01T11:08:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 291 ms | 2027-01-01T11:04:27Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2027-01-01T11:07:32Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 20 ms | 2027-01-01T11:06:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `UNKNOWN` | 2 | 403 | 84 ms | 2027-01-01T11:07:32Z | HTTP 403 forbidden (could be regional limits or access control) |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 102 ms | 2027-01-01T11:07:38Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 16 ms | 2027-01-01T11:08:04Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 109 ms | 2027-01-01T11:08:20Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 118 ms | 2027-01-01T11:08:28Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 99 ms | 2027-01-01T11:08:34Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 294 ms | 2027-01-01T11:05:38Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | 503 | 4 ms | 2027-01-01T11:06:58Z | HTTP 503 (server error) |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 95 ms | 2027-01-01T11:06:47Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2027-01-01T11:07:53Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2027-01-01T11:08:12Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:03:36Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| CTB Perth Movies Channel | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:03:37Z | connection error: ConnectError: All connection attempts failed |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2027-01-01T11:03:45Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2027-01-01T11:03:42Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2027-01-01T11:06:20Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 763 ms | 2027-01-01T11:06:10Z |  |
| Das Erste | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2027-01-01T11:07:02Z | 1080p |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2027-01-01T11:04:15Z | 1080p |
| DBS TV | `VERIFIED_WORKING` | 5 | 200 | 12 ms | 2027-01-01T11:05:25Z |  |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 60 ms | 2027-01-01T11:06:47Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2027-01-01T11:07:52Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 1092 ms | 2027-01-01T11:04:45Z |  |
| Detroit Channel 10 | `UNKNOWN` | 2 | 403 | 82 ms | 2027-01-01T11:06:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 21 | `UNKNOWN` | 2 | 403 | 14 ms | 2027-01-01T11:07:51Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 22 | `UNKNOWN` | 2 | 403 | 80 ms | 2027-01-01T11:08:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 68 | `UNKNOWN` | 2 | 403 | 104 ms | 2027-01-01T11:08:21Z | HTTP 403 forbidden (could be regional limits or access control) |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 490 ms | 2027-01-01T11:03:45Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2027-01-01T11:08:12Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2027-01-01T11:08:22Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 1031 ms | 2027-01-01T11:06:22Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 1025 ms | 2027-01-01T11:07:51Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 778 ms | 2027-01-01T11:08:17Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 1270 ms | 2027-01-01T11:08:32Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2027-01-01T11:08:42Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 1021 ms | 2027-01-01T11:08:50Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 778 ms | 2027-01-01T11:08:59Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 777 ms | 2027-01-01T11:09:08Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 778 ms | 2027-01-01T11:09:16Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 778 ms | 2027-01-01T11:09:24Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 1054 ms | 2027-01-01T11:09:32Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 778 ms | 2027-01-01T11:09:41Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 779 ms | 2027-01-01T11:09:49Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 778 ms | 2027-01-01T11:09:57Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 1024 ms | 2027-01-01T11:10:05Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 3196 ms | 2027-01-01T11:04:04Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 744 ms | 2027-01-01T11:06:00Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2027-01-01T11:03:50Z | 1080p |
| DR1 | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-01T11:07:06Z | 1080p |
| DT Play | `UNAVAILABLE` | 2 | 404 | 457 ms | 2027-01-01T11:03:45Z | HTTP 404 (stream not found) |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2027-01-01T11:05:53Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2027-01-01T11:06:42Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 689 ms | 2027-01-01T11:05:39Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 283 ms | 2027-01-01T11:07:02Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 24 ms | 2027-01-01T11:07:01Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2027-01-01T11:07:02Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 1251 ms | 2027-01-01T11:05:08Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 1239 ms | 2027-01-01T11:07:42Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 980 ms | 2027-01-01T11:05:10Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 738 ms | 2027-01-01T11:07:43Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 978 ms | 2027-01-01T11:08:43Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 1024 ms | 2027-01-01T11:08:11Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 1021 ms | 2027-01-01T11:08:35Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 963 ms | 2027-01-01T11:08:24Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 619 ms | 2027-01-01T11:05:50Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2027-01-01T11:06:27Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2027-01-01T11:06:28Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2027-01-01T11:07:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 90 ms | 2027-01-01T11:04:20Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 401 ms | 2027-01-01T11:04:28Z | 1080p |
| eldo.TV | `VERIFIED_WORKING` | 5 | 200 | 109 ms | 2027-01-01T11:05:30Z |  |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 544 ms | 2027-01-01T11:04:13Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2027-01-01T11:06:58Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2027-01-01T11:06:24Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 583 ms | 2027-01-01T11:06:00Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 141 ms | 2027-01-01T11:08:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2027-01-01T11:07:07Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2027-01-01T11:07:58Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2027-01-01T11:07:37Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 860 ms | 2027-01-01T11:04:22Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 571 ms | 2027-01-01T11:08:07Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2027-01-01T11:08:07Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2027-01-01T11:08:21Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2027-01-01T11:08:32Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2027-01-01T11:08:50Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2027-01-01T11:08:52Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2027-01-01T11:08:42Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2027-01-01T11:07:40Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2027-01-01T11:08:45Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2027-01-01T11:04:36Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-01T11:08:37Z | 720p |
| Farra Play | `UNAVAILABLE` | 2 | 404 | 133 ms | 2027-01-01T11:05:58Z | HTTP 404 (stream not found) |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2027-01-01T11:03:33Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:04:17Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2027-01-01T11:06:47Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 73 ms | 2027-01-01T11:07:32Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 573 ms | 2027-01-01T11:07:44Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2027-01-01T11:07:06Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:05:50Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2027-01-01T11:05:42Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 76 ms | 2027-01-01T11:06:47Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 128 ms | 2027-01-01T11:06:47Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2027-01-01T11:08:23Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 26 ms | 2027-01-01T11:07:08Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 230 ms | 2027-01-01T11:08:16Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-01T11:07:58Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 491 ms | 2027-01-01T11:05:50Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2027-01-01T11:03:36Z |  |
| Fun Vision | `VERIFIED_WORKING` | 5 | 200 | 1236 ms | 2027-01-01T11:06:56Z | 1080p |
| FX 1 | `TIMEOUT` | 2 | – | – | 2027-01-01T11:05:01Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 278 ms | 2027-01-01T11:05:01Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 277 ms | 2027-01-01T11:05:42Z | 720p |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2027-01-01T11:07:06Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2027-01-01T11:06:48Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2027-01-01T11:07:58Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2027-01-01T11:08:23Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:06:35Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 499 ms | 2027-01-01T11:04:28Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2027-01-01T11:06:10Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 630 ms | 2027-01-01T11:06:11Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 274 ms | 2027-01-01T11:06:29Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 1245 ms | 2027-01-01T11:04:05Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 681 ms | 2027-01-01T11:04:49Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 1070 ms | 2027-01-01T11:04:06Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2027-01-01T11:07:28Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 812 ms | 2027-01-01T11:03:51Z | 1080p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:04:06Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:03:45Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNKNOWN` | 2 | 403 | 14 ms | 2027-01-01T11:07:32Z | HTTP 403 forbidden (could be regional limits or access control) |
| HKTV | `GEO_RESTRICTED` | 2 | 403 | 15 ms | 2027-01-01T11:06:48Z | HTTP 403 for a stream known or hinted to be region-limited |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1782 ms | 2027-01-01T11:05:10Z | 352p |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 1098 ms | 2027-01-01T11:05:11Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1571 ms | 2027-01-01T11:05:11Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:05:12Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1041 ms | 2027-01-01T11:05:15Z | 720p |
| HLDG-DTV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:05:16Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 1606 ms | 2027-01-01T11:05:16Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 1365 ms | 2027-01-01T11:05:19Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1751 ms | 2027-01-01T11:05:19Z |  |
| HOY TV | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2027-01-01T11:07:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2027-01-01T11:05:50Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2027-01-01T11:04:28Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 1519 ms | 2027-01-01T11:04:06Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2027-01-01T11:06:00Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2027-01-01T11:04:12Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 395 ms | 2027-01-01T11:06:35Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1210 ms | 2027-01-01T11:04:50Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 57 ms | 2027-01-01T11:04:39Z |  |
| ICONE TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:03:45Z | no response within 10s |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:03:37Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T11:06:42Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2027-01-01T11:06:29Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2027-01-01T11:04:39Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2027-01-01T11:06:01Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 379 ms | 2027-01-01T11:07:48Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 937 ms | 2027-01-01T11:07:11Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2027-01-01T11:04:51Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2027-01-01T11:04:28Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 927 ms | 2027-01-01T11:06:01Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2027-01-01T11:04:39Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 337 ms | 2027-01-01T11:06:42Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:08:05Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 562 ms | 2027-01-01T11:06:36Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2027-01-01T11:06:11Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:08:20Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:08:24Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 501 ms | 2027-01-01T11:03:34Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 562 ms | 2027-01-01T11:08:07Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2027-01-01T11:04:14Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 869 ms | 2027-01-01T11:04:06Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 741 ms | 2027-01-01T11:05:45Z |  |
| Jingmen Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1114 ms | 2027-01-01T11:04:07Z |  |
| Jogja TV | `VERIFIED_WORKING` | 5 | 200 | 943 ms | 2027-01-01T11:04:46Z |  |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2027-01-01T11:05:03Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 325 ms | 2027-01-01T11:04:12Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 606 ms | 2027-01-01T11:05:05Z |  |
| Kan 11 | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2027-01-01T11:07:09Z | 1080p |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:03:40Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 342 ms | 2027-01-01T11:07:28Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2027-01-01T11:05:38Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 477 ms | 2027-01-01T11:06:01Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T11:06:39Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 426 ms | 2027-01-01T11:07:13Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:03:59Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 252 ms | 2027-01-01T11:07:04Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 41 ms | 2027-01-01T11:03:47Z |  |
| Kriti TV | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2027-01-01T11:07:08Z | 1080p |
| KTK | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:05:22Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 1263 ms | 2027-01-01T11:05:19Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2027-01-01T11:06:40Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 76 ms | 2027-01-01T11:06:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 750 ms | 2027-01-01T11:07:08Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2027-01-01T11:08:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 9 ms | 2027-01-01T11:08:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2027-01-01T11:08:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 9 ms | 2027-01-01T11:08:36Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 7 ms | 2027-01-01T11:04:29Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 11 ms | 2027-01-01T11:07:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 37 ms | 2027-01-01T11:07:07Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 71 ms | 2027-01-01T11:05:51Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 118 ms | 2027-01-01T11:07:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 202 ms | 2027-01-01T11:06:48Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 1058 ms | 2027-01-01T11:06:54Z | 1080p |
| Larivision TV | `INVALID_STREAM` | 4 | 200 | 165 ms | 2027-01-01T11:04:21Z | segment bytes are not a recognised media container |
| Laura Dave Media TV | `VERIFIED_WORKING` | 5 | 200 | 984 ms | 2027-01-01T11:03:59Z | 720p |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 32 ms | 2027-01-01T11:06:48Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2027-01-01T11:04:37Z | 720p |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:06:21Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2027-01-01T11:04:40Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 501 ms | 2027-01-01T11:03:54Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 273 ms | 2027-01-01T11:06:49Z | HTTP 404 (stream not found) |
| LIVExLIVE | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2027-01-01T11:06:49Z | 1080p |
| Love TV | `UNAVAILABLE` | 2 | 404 | 522 ms | 2027-01-01T11:08:21Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2027-01-01T11:05:29Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2027-01-01T11:07:43Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 131 ms | 2027-01-01T11:08:08Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 36 ms | 2027-01-01T11:08:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2027-01-01T11:08:26Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:05:30Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 636 ms | 2027-01-01T11:07:17Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-01T11:04:21Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T11:05:30Z | 720p |
| M-Net HD | `UNAVAILABLE` | 2 | 500 | 405 ms | 2027-01-01T11:05:38Z | HTTP 500 (server error) |
| M-Net Info | `UNAVAILABLE` | 2 | 500 | 453 ms | 2027-01-01T11:07:44Z | HTTP 500 (server error) |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 518 ms | 2027-01-01T11:05:38Z | unexpected content type text/html |
| M-Net Sport | `UNAVAILABLE` | 2 | 500 | 399 ms | 2027-01-01T11:08:08Z | HTTP 500 (server error) |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 283 ms | 2027-01-01T11:05:42Z |  |
| Madaniyat | `VERIFIED_WORKING` | 5 | 200 | 785 ms | 2027-01-01T11:07:42Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 25 ms | 2027-01-01T11:04:29Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 18 ms | 2027-01-01T11:04:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| Master Chefs Academy TV | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2027-01-01T11:06:44Z |  |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 375 ms | 2027-01-01T11:03:40Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 46 ms | 2027-01-01T11:06:54Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 328 ms | 2027-01-01T11:03:47Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2027-01-01T11:06:22Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 238 ms | 2027-01-01T11:07:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 216 ms | 2027-01-01T11:07:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 218 ms | 2027-01-01T11:07:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2027-01-01T11:03:34Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2027-01-01T11:05:01Z |  |
| Metaleitor TV | `VERIFIED_WORKING` | 5 | 200 | 91 ms | 2027-01-01T11:07:33Z |  |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 538 ms | 2027-01-01T11:03:52Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-01T11:05:51Z |  |
| Mir Belogorya | `VERIFIED_WORKING` | 5 | 200 | 686 ms | 2027-01-01T11:06:12Z | 1080p |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 984 ms | 2027-01-01T11:05:39Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 676 ms | 2027-01-01T11:07:47Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 1010 ms | 2027-01-01T11:08:12Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 805 ms | 2027-01-01T11:08:27Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2027-01-01T11:06:30Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2027-01-01T11:05:32Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2027-01-01T11:07:44Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 732 ms | 2027-01-01T11:05:32Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2027-01-01T11:04:12Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 456 ms | 2027-01-01T11:05:31Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 691 ms | 2027-01-01T11:04:44Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 477 ms | 2027-01-01T11:06:24Z |  |
| MSJ TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:05:09Z | no response within 10s |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 270 ms | 2027-01-01T11:06:49Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2027-01-01T11:04:39Z | 1080p |
| Nanduti | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2027-01-01T11:05:58Z |  |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2027-01-01T11:06:14Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2027-01-01T11:04:33Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 542 ms | 2027-01-01T11:08:27Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2027-01-01T11:06:01Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 154 ms | 2027-01-01T11:06:50Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2027-01-01T11:07:55Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2027-01-01T11:08:14Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2027-01-01T11:06:50Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2027-01-01T11:04:33Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2027-01-01T11:04:17Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2027-01-01T11:07:37Z | 1080p |
| NDR Fernsehen Niedersachsen | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2027-01-01T11:08:05Z | 1080p |
| NDR Fernsehen Schleswig-Holstein | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2027-01-01T11:08:21Z | 1080p |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2027-01-01T11:07:10Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2027-01-01T11:07:11Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 576 ms | 2027-01-01T11:07:35Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 893 ms | 2027-01-01T11:04:08Z |  |
| Nevskiy | `VERIFIED_WORKING` | 5 | 200 | 1111 ms | 2027-01-01T11:08:12Z | 720p |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2027-01-01T11:03:33Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 1082 ms | 2027-01-01T11:05:43Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2027-01-01T11:07:14Z | 720p |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 871 ms | 2027-01-01T11:04:33Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2027-01-01T11:07:06Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2027-01-01T11:03:46Z |  |
| Novosadska TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:06:04Z | no response within 10s |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2027-01-01T11:07:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2027-01-01T11:04:18Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2027-01-01T11:06:50Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2027-01-01T11:07:56Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 207 ms | 2027-01-01T11:08:14Z |  |
| NTK TV | `VERIFIED_WORKING` | 5 | 200 | 644 ms | 2027-01-01T11:06:38Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 26 ms | 2027-01-01T11:06:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 25 ms | 2027-01-01T11:08:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 23 ms | 2027-01-01T11:07:51Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 18 ms | 2027-01-01T11:08:21Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2027-01-01T11:04:29Z | 1080p |
| Oireachtas TV | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2027-01-01T11:04:46Z | 720p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2027-01-01T11:04:29Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 1170 ms | 2027-01-01T11:04:19Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 370 ms | 2027-01-01T11:04:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 378 ms | 2027-01-01T11:07:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 1017 ms | 2027-01-01T11:04:51Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 364 ms | 2027-01-01T11:05:51Z | 1080p |
| ONE | `GEO_RESTRICTED` | 2 | 403 | 218 ms | 2027-01-01T11:07:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2027-01-01T11:08:22Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 774 ms | 2027-01-01T11:06:36Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 1140 ms | 2027-01-01T11:03:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 527 ms | 2027-01-01T11:03:31Z |  |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 408 ms | 2027-01-01T11:03:31Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 401 ms | 2027-01-01T11:03:54Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 1526 ms | 2027-01-01T11:05:19Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 331 ms | 2027-01-01T11:05:02Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2027-01-01T11:05:25Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2027-01-01T11:04:38Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2027-01-01T11:06:50Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2027-01-01T11:03:51Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 601 ms | 2027-01-01T11:05:58Z |  |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2027-01-01T11:07:36Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2027-01-01T11:04:46Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 43 ms | 2027-01-01T11:08:22Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2027-01-01T11:08:29Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2027-01-01T11:07:56Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2027-01-01T11:08:14Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2027-01-01T11:06:50Z | 720p |
| PBS | `VERIFIED_WORKING` | 5 | 200 | 66 ms | 2027-01-01T11:06:50Z | 1080p |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 1316 ms | 2027-01-01T11:05:04Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 652 ms | 2027-01-01T11:07:41Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 1863 ms | 2027-01-01T11:08:09Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2027-01-01T11:06:36Z | no response within 10s |
| Perviy otdel | `VERIFIED_WORKING` | 5 | 200 | 917 ms | 2027-01-01T11:08:24Z | 720p |
| Pes | `VERIFIED_WORKING` | 5 | 200 | 736 ms | 2027-01-01T11:08:35Z | 720p |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 277 ms | 2027-01-01T11:07:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2027-01-01T11:08:31Z | 480p |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2027-01-01T11:03:31Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 636 ms | 2027-01-01T11:04:14Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 1065 ms | 2027-01-01T11:06:30Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 1202 ms | 2027-01-01T11:07:51Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 809 ms | 2027-01-01T11:08:15Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 1330 ms | 2027-01-01T11:08:25Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 1282 ms | 2027-01-01T11:08:35Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 818 ms | 2027-01-01T11:08:42Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 806 ms | 2027-01-01T11:08:49Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2027-01-01T11:05:05Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2027-01-01T11:04:52Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-01T11:05:32Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:05:34Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2027-01-01T11:07:21Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2027-01-01T11:08:00Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2027-01-01T11:08:18Z |  |
| Qmusic | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2027-01-01T11:05:45Z | 720p |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2027-01-01T11:05:22Z | no response within 10s |
| QPVN | `UNAVAILABLE` | 3 | 200 | 1720 ms | 2027-01-01T11:06:54Z | variant playlist: HTTP 404 (stream not found) |
| QTV Gambia | `VERIFIED_WORKING` | 5 | 200 | 1112 ms | 2027-01-01T11:04:38Z |  |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2027-01-01T11:06:21Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 8 ms | 2027-01-01T11:08:23Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 851 ms | 2027-01-01T11:05:46Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2027-01-01T11:04:41Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2027-01-01T11:05:04Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 674 ms | 2027-01-01T11:03:54Z | 1080p |
| Radio Ticino Channel | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2027-01-01T11:03:53Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 461 ms | 2027-01-01T11:05:46Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 425 ms | 2027-01-01T11:05:54Z | 1080p |
| Radyo Gunes | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2027-01-01T11:06:31Z |  |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 140 ms | 2027-01-01T11:08:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 231 ms | 2027-01-01T11:08:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 211 ms | 2027-01-01T11:05:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 441 ms | 2027-01-01T11:05:05Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 153 ms | 2027-01-01T11:08:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 163 ms | 2027-01-01T11:07:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 165 ms | 2027-01-01T11:08:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 11 ms | 2027-01-01T11:07:14Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 127 ms | 2027-01-01T11:08:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 200 ms | 2027-01-01T11:08:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 192 ms | 2027-01-01T11:08:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 175 ms | 2027-01-01T11:08:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 191 ms | 2027-01-01T11:08:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:04:44Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 30 ms | 2027-01-01T11:06:51Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 218 ms | 2027-01-01T11:07:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 218 ms | 2027-01-01T11:07:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `VERIFIED_WORKING` | 5 | 200 | 759 ms | 2027-01-01T11:06:14Z | 576p |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2027-01-01T11:06:52Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2027-01-01T11:06:02Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 23 ms | 2027-01-01T11:03:31Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2027-01-01T11:07:04Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 790 ms | 2027-01-01T11:04:38Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 11 ms | 2027-01-01T11:08:28Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 494 ms | 2027-01-01T11:08:35Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `UNKNOWN` | 2 | 403 | 45 ms | 2027-01-01T11:07:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 46 ms | 2027-01-01T11:07:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-01T11:05:31Z | 1080p |
| RTL Tele Letzebuerg | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2027-01-01T11:05:31Z | 1080p |
| RTL Web Radio TV | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-01T11:05:31Z | 1080p |
| RTL Zwee | `VERIFIED_WORKING` | 5 | 200 | 123 ms | 2027-01-01T11:07:45Z | 1080p |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 926 ms | 2027-01-01T11:03:41Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 941 ms | 2027-01-01T11:03:41Z | 480p |
| RTRS plus | `UNAVAILABLE` | 3 | 200 | 630 ms | 2027-01-01T11:03:39Z | variant playlist: HTTP 404 (stream not found) |
| RTRS TV | `VERIFIED_WORKING` | 5 | 200 | 375 ms | 2027-01-01T11:03:39Z |  |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 90 ms | 2027-01-01T11:05:46Z | 1080p |
| RTV Noord | `VERIFIED_WORKING` | 5 | 200 | 95 ms | 2027-01-01T11:07:18Z | 1080p |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2027-01-01T11:06:05Z |  |
| RTV Utrecht | `VERIFIED_WORKING` | 5 | 200 | 79 ms | 2027-01-01T11:07:18Z | 1080p |
| RTV Zenica | `VERIFIED_WORKING` | 5 | 200 | 667 ms | 2027-01-01T11:03:39Z |  |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 1037 ms | 2027-01-01T11:06:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 285 ms | 2027-01-01T11:04:56Z | 1080p |
| S1 | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2027-01-01T11:07:49Z |  |
| S4C | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2027-01-01T11:07:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 921 ms | 2027-01-01T11:04:46Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 881 ms | 2027-01-01T11:06:15Z | 1080p |
| Samarra TV | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2027-01-01T11:04:57Z | 576p |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 1130 ms | 2027-01-01T11:07:10Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 1132 ms | 2027-01-01T11:08:00Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2027-01-01T11:03:51Z |  |
| Señal Colombia | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2027-01-01T11:06:59Z |  |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2027-01-01T11:07:14Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 694 ms | 2027-01-01T11:06:02Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 354 ms | 2027-01-01T11:03:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 233 ms | 2027-01-01T11:06:52Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:03:31Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2027-01-01T11:04:57Z | 1080p |
| Shandong TV Life Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:04:11Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shandong TV Qilu Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:07:35Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2027-01-01T11:06:15Z | 1080p |
| Shef | `VERIFIED_WORKING` | 5 | 200 | 716 ms | 2027-01-01T11:08:42Z | 720p |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2027-01-01T11:04:42Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2027-01-01T11:03:37Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 612 ms | 2027-01-01T11:04:13Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 821 ms | 2027-01-01T11:06:37Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 810 ms | 2027-01-01T11:07:35Z |  |
| Skoraya pomoshch | `VERIFIED_WORKING` | 5 | 200 | 917 ms | 2027-01-01T11:08:49Z | 720p |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 26 ms | 2027-01-01T11:03:31Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2027-01-01T11:03:31Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 145 ms | 2027-01-01T11:06:35Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 1344 ms | 2027-01-01T11:05:03Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2027-01-01T11:03:55Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2027-01-01T11:04:39Z |  |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2027-01-01T11:08:32Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:06:31Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNKNOWN` | 2 | 403 | 11 ms | 2027-01-01T11:07:32Z | HTTP 403 forbidden (could be regional limits or access control) |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 395 ms | 2027-01-01T11:07:09Z |  |
| Stingray Classica | `VERIFIED_WORKING` | 5 | 200 | 51 ms | 2027-01-01T11:03:52Z | 1080p |
| Stingray DJAZZ | `VERIFIED_WORKING` | 5 | 200 | 13 ms | 2027-01-01T11:07:34Z | 1080p |
| Stingray Everything '80s | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2027-01-01T11:08:03Z | 1080p |
| Stingray Hit List | `VERIFIED_WORKING` | 5 | 200 | 43 ms | 2027-01-01T11:08:19Z | 1080p |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 51 ms | 2027-01-01T11:08:25Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2027-01-01T11:08:33Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2027-01-01T11:08:37Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2027-01-01T11:08:40Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-01T11:08:43Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2027-01-01T11:08:46Z | 1080p |
| Stingray The Spa | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2027-01-01T11:08:49Z | 1080p |
| Stingray Today's K-Pop | `VERIFIED_WORKING` | 5 | 200 | 50 ms | 2027-01-01T11:08:52Z | 1080p |
| STOU Channel | `UNAVAILABLE` | 2 | 404 | 1591 ms | 2027-01-01T11:06:23Z | HTTP 404 (stream not found) |
| Streekstad Central | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2027-01-01T11:05:46Z |  |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2027-01-01T11:08:04Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 425 ms | 2027-01-01T11:07:34Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2027-01-01T11:07:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2027-01-01T11:08:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 21 ms | 2027-01-01T11:08:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `VERIFIED_WORKING` | 5 | 200 | 263 ms | 2027-01-01T11:03:36Z | 1080p |
| Swamiji TV Australian | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2027-01-01T11:07:34Z | 1080p |
| Swamiji TV European | `VERIFIED_WORKING` | 5 | 200 | 264 ms | 2027-01-01T11:08:03Z | 1080p |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 231 ms | 2027-01-01T11:07:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 225 ms | 2027-01-01T11:07:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 343 ms | 2027-01-01T11:08:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 750 ms | 2027-01-01T11:03:34Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 256 ms | 2027-01-01T11:07:02Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 151 ms | 2027-01-01T11:05:27Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2027-01-01T11:06:54Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 241 ms | 2027-01-01T11:07:40Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2027-01-01T11:08:07Z | 720p |
| TBCN | `UNKNOWN` | 2 | 403 | 13 ms | 2027-01-01T11:06:52Z | HTTP 403 forbidden (could be regional limits or access control) |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 1295 ms | 2027-01-01T11:05:21Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2027-01-01T11:06:06Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2027-01-01T11:07:48Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2027-01-01T11:09:06Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2027-01-01T11:08:21Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2027-01-01T11:08:44Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-01T11:04:31Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 840 ms | 2027-01-01T11:06:03Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 609 ms | 2027-01-01T11:06:04Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-01T11:04:41Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2027-01-01T11:08:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:04:37Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2027-01-01T11:06:38Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:05:52Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 14 ms | 2027-01-01T11:07:07Z | HTTP 400 |
| TeleMia Extra | `VERIFIED_WORKING` | 5 | 200 | 394 ms | 2027-01-01T11:07:41Z |  |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 393 ms | 2027-01-01T11:05:05Z |  |
| Telemotril | `UNAVAILABLE` | 2 | 404 | 294 ms | 2027-01-01T11:04:32Z | HTTP 404 (stream not found) |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 1197 ms | 2027-01-01T11:05:05Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2027-01-01T11:06:52Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2027-01-01T11:03:40Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2027-01-01T11:05:55Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 423 ms | 2027-01-01T11:06:04Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 409 ms | 2027-01-01T11:05:35Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:05:05Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 371 ms | 2027-01-01T11:06:32Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 2318 ms | 2027-01-01T11:06:55Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 1208 ms | 2027-01-01T11:06:23Z | 1080p |
| The Indie Beat Television | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2027-01-01T11:06:53Z | 720p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2027-01-01T11:08:01Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 633 ms | 2027-01-01T11:04:52Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 732 ms | 2027-01-01T11:04:44Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2027-01-01T11:04:32Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 486 ms | 2027-01-01T11:07:57Z | HTTP 401 (authentication required) |
| TJK TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:06:32Z | no response within 10s |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2027-01-01T11:04:38Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2027-01-01T11:07:45Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2027-01-01T11:08:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 689 ms | 2027-01-01T11:06:24Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2027-01-01T11:05:39Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 672 ms | 2027-01-01T11:07:41Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 528 ms | 2027-01-01T11:05:52Z | 1080p |
| TRT 1 | `UNAVAILABLE` | 4 | 200 | 109 ms | 2027-01-01T11:07:26Z | segment: HTTP 404 (stream not found) |
| TRT 2 | `UNKNOWN` | 2 | 403 | 12 ms | 2027-01-01T11:07:29Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Arabi | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2027-01-01T11:07:28Z | 1440p |
| TRT Avaz | `UNAVAILABLE` | 4 | 200 | 111 ms | 2027-01-01T11:07:29Z | segment: HTTP 404 (stream not found) |
| TRT Belgesel | `UNKNOWN` | 2 | 403 | 11 ms | 2027-01-01T11:07:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2027-01-01T11:07:27Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 722 ms | 2027-01-01T11:07:28Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 387 ms | 2027-01-01T11:07:29Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2027-01-01T11:07:29Z | 720p |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2027-01-01T11:07:26Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2027-01-01T11:07:30Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2027-01-01T11:07:27Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2027-01-01T11:07:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 123 ms | 2027-01-01T11:07:31Z | 1440p |
| TRT World | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2027-01-01T11:07:25Z | 1440p |
| TSV | `UNKNOWN` | 2 | 403 | 729 ms | 2027-01-01T11:05:36Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2027-01-01T11:06:32Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2027-01-01T11:04:20Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 526 ms | 2027-01-01T11:06:56Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 31 ms | 2027-01-01T11:05:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2027-01-01T11:03:49Z | no response within 10s |
| TV Câmara | `VERIFIED_WORKING` | 5 | 200 | 928 ms | 2027-01-01T11:06:56Z | 1080p |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 539 ms | 2027-01-01T11:04:22Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 1183 ms | 2027-01-01T11:03:48Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 456 ms | 2027-01-01T11:06:33Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 617 ms | 2027-01-01T11:06:06Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 343 ms | 2027-01-01T11:04:22Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 417 ms | 2027-01-01T11:06:20Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 757 ms | 2027-01-01T11:05:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 677 ms | 2027-01-01T11:06:06Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2027-01-01T11:06:16Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 187 ms | 2027-01-01T11:05:47Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 690 ms | 2027-01-01T11:03:56Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2027-01-01T11:03:40Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 598 ms | 2027-01-01T11:06:57Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:03:34Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2027-01-01T11:06:17Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 364 ms | 2027-01-01T11:07:13Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 39 ms | 2027-01-01T11:07:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 27 ms | 2027-01-01T11:04:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 113 ms | 2027-01-01T11:07:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 21 ms | 2027-01-01T11:08:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 16 ms | 2027-01-01T11:08:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 16 ms | 2027-01-01T11:08:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2027-01-01T11:08:28Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 784 ms | 2027-01-01T11:06:38Z | HTTP 404 (stream not found) |
| TVC Benin | `UNKNOWN` | 2 | 403 | 22 ms | 2027-01-01T11:03:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 318 ms | 2027-01-01T11:07:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 283 ms | 2027-01-01T11:07:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 283 ms | 2027-01-01T11:08:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 275 ms | 2027-01-01T11:07:18Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2027-01-01T11:07:38Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 280 ms | 2027-01-01T11:08:04Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 606 ms | 2027-01-01T11:08:33Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 278 ms | 2027-01-01T11:08:20Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 889 ms | 2027-01-01T11:06:58Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2027-01-01T11:08:24Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2027-01-01T11:05:55Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 438 ms | 2027-01-01T11:05:56Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 1275 ms | 2027-01-01T11:04:46Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 232 ms | 2027-01-01T11:03:48Z |  |
| TVM Internacional | `VERIFIED_WORKING` | 5 | 200 | 1177 ms | 2027-01-01T11:07:48Z |  |
| TVM | `AUTH_REQUIRED` | 2 | 401 | 291 ms | 2027-01-01T11:05:40Z | HTTP 401 (authentication required) |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 1727 ms | 2027-01-01T11:05:42Z |  |
| TVMnews+ | `UNKNOWN` | 2 | 403 | 343 ms | 2027-01-01T11:05:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVMsport+ | `UNKNOWN` | 2 | 403 | 359 ms | 2027-01-01T11:07:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2027-01-01T11:07:39Z | 1440p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 269 ms | 2027-01-01T11:07:21Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2027-01-01T11:07:21Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2027-01-01T11:07:22Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 243 ms | 2027-01-01T11:07:24Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 209 ms | 2027-01-01T11:07:25Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 205 ms | 2027-01-01T11:07:24Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 29 ms | 2027-01-01T11:07:24Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 189 ms | 2027-01-01T11:07:17Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2027-01-01T11:07:25Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 256 ms | 2027-01-01T11:07:25Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 534 ms | 2027-01-01T11:07:09Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2027-01-01T11:07:59Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 300 ms | 2027-01-01T11:05:49Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 319 ms | 2027-01-01T11:07:47Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 284 ms | 2027-01-01T11:08:10Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `INVALID_STREAM` | 3 | 200 | 409 ms | 2027-01-01T11:08:21Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 380 ms | 2027-01-01T11:08:25Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 48 ms | 2027-01-01T11:08:32Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 292 ms | 2027-01-01T11:08:36Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 137 ms | 2027-01-01T11:08:39Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 262 ms | 2027-01-01T11:08:41Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2027-01-01T11:05:49Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -2] Name or service not known |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 34 ms | 2027-01-01T11:08:43Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `INVALID_STREAM` | 3 | 200 | 485 ms | 2027-01-01T11:08:45Z | manifest: body does not start with #EXTM3U |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 723 ms | 2027-01-01T11:03:57Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 732 ms | 2027-01-01T11:05:24Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 55 ms | 2027-01-01T11:05:39Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 182 ms | 2027-01-01T11:07:14Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:05:41Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 1148 ms | 2027-01-01T11:06:17Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2027-01-01T11:05:36Z | 1080p |
| UTRK | `VERIFIED_WORKING` | 5 | 200 | 780 ms | 2027-01-01T11:08:10Z |  |
| UTV | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:04:22Z | connection error: ConnectError: All connection attempts failed |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 446 ms | 2027-01-01T11:04:22Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 417 ms | 2027-01-01T11:07:37Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 341 ms | 2027-01-01T11:08:07Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2027-01-01T11:08:21Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 624 ms | 2027-01-01T11:04:32Z |  |
| VH010 Robot Music Television | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2027-01-01T11:08:20Z | 540p |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 650 ms | 2027-01-01T11:05:31Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 905 ms | 2027-01-01T11:05:04Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 3429 ms | 2027-01-01T11:04:53Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:06:17Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 220 ms | 2027-01-01T11:05:37Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 735 ms | 2027-01-01T11:07:09Z | 720p |
| VSCTV | `UNKNOWN` | 2 | 403 | 11 ms | 2027-01-01T11:06:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 1016 ms | 2027-01-01T11:05:50Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 652 ms | 2027-01-01T11:03:59Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 798 ms | 2027-01-01T11:04:53Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 231 ms | 2027-01-01T11:06:53Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2027-01-01T11:07:05Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:06:53Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 52 ms | 2027-01-01T11:08:12Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 71 ms | 2027-01-01T11:08:22Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 173 ms | 2027-01-01T11:07:52Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 64 ms | 2027-01-01T11:08:30Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 63 ms | 2027-01-01T11:07:31Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 383 ms | 2027-01-01T11:06:53Z | unsafe URL in manifest: port 3594 not allowed |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 226 ms | 2027-01-01T11:03:33Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2027-01-01T11:08:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2027-01-01T11:07:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2027-01-01T11:07:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2027-01-01T11:04:20Z | 720p |
| YourTime TV | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2027-01-01T11:05:03Z | 1080p |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-01T11:08:36Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 188 ms | 2027-01-01T11:08:39Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2027-01-01T11:06:38Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-01T11:06:33Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 973 ms | 2027-01-01T11:04:54Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 971 ms | 2027-01-01T11:07:40Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 1195 ms | 2027-01-01T11:08:11Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 224 ms | 2027-01-01T11:07:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `GEO_RESTRICTED` | 2 | 403 | 225 ms | 2027-01-01T11:07:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 242 ms | 2027-01-01T11:07:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2027-01-01T11:08:55Z | 1080p |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 366 ms | 2027-01-01T11:05:49Z | HTTP 404 (stream not found) |
| ZikaTV | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2027-01-01T11:04:37Z |  |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 938 ms | 2027-01-01T11:08:24Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 282 ms | 2027-01-01T11:05:40Z |  |

## Changes since the previous run

Compared with the run at 2027-01-01T00:41:30Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 0 |
| Newly quarantined | 0 |
| Restored (verified again after quarantine) | 1 |
| Removed from publication | 0 |

Published 688 · verified playlist 613 · quarantined 155 · pending authorization 0 · integrity OK. Details: `reports/changes.md`.

Tiers: official 688 (613 verified) · community 5504 verified / 1109 untested · free VOD 15543 items.
