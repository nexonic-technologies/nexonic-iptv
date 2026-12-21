# Verification report

- Run: `run-20261221T075422Z`
- Started: 2026-12-21T07:54:22Z (UTC) · Finished: 2026-12-21T08:05:42Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 863

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 2 |
| `GEO_RESTRICTED` | 70 |
| `INVALID_STREAM` | 9 |
| `TIMEOUT` | 31 |
| `UNAVAILABLE` | 143 |
| `UNKNOWN` | 58 |
| `VERIFIED_WORKING` | 550 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:56:49Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 60 ms | 2026-12-21T07:55:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 9 ms | 2026-12-21T07:55:11Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-21T07:58:18Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-21T07:55:50Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 395 ms | 2026-12-21T07:55:11Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2026-12-21T07:56:59Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2026-12-21T07:57:26Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-21T07:58:32Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 387 ms | 2026-12-21T07:58:49Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 452 ms | 2026-12-21T07:58:55Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2026-12-21T07:59:00Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-21T07:59:06Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2026-12-21T07:59:10Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2026-12-21T07:59:14Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2026-12-21T07:59:19Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2026-12-21T07:59:23Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 238 ms | 2026-12-21T07:57:51Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2026-12-21T07:57:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2026-12-21T07:58:48Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 21 ms | 2026-12-21T07:58:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-21T07:57:51Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2026-12-21T07:58:35Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 271 ms | 2026-12-21T07:57:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2026-12-21T07:55:23Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2026-12-21T07:55:23Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-21T07:57:09Z |  |
| 5 minut tishiny | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:50Z | connection error: ConnectError: All connection attempts failed |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-21T07:54:44Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 1268 ms | 2026-12-21T07:56:50Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2026-12-21T07:55:11Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 555 ms | 2026-12-21T07:56:26Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:54:22Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 708 ms | 2026-12-21T07:55:35Z |  |
| Abai TV | `UNKNOWN` | 4 | 200 | 569 ms | 2026-12-21T07:57:59Z | request budget exhausted |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 225 ms | 2026-12-21T07:54:22Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 136 ms | 2026-12-21T07:58:15Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 940 ms | 2026-12-21T07:55:59Z |  |
| ACN TV | `VERIFIED_WORKING` | 5 | 200 | 166 ms | 2026-12-21T07:54:50Z |  |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 362 ms | 2026-12-21T07:57:21Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:45Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2026-12-21T07:57:22Z |  |
| Afontovo | `TIMEOUT` | 2 | – | – | 2026-12-21T07:56:50Z | no response within 10s |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2026-12-21T07:59:28Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-21T07:59:32Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2026-12-21T07:56:16Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 309 ms | 2026-12-21T07:55:24Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2026-12-21T07:54:22Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2026-12-21T07:58:39Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2026-12-21T07:58:51Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2026-12-21T07:58:15Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 256 ms | 2026-12-21T07:58:03Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-21T07:58:03Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 247 ms | 2026-12-21T07:58:04Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-21T07:56:39Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2026-12-21T07:55:36Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 411 ms | 2026-12-21T07:55:45Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2026-12-21T07:54:23Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-21T07:55:11Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:58:29Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 746 ms | 2026-12-21T07:54:24Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:57:56Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `UNAVAILABLE` | 4 | 200 | 239 ms | 2026-12-21T07:56:32Z | connection error: ConnectError |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 1032 ms | 2026-12-21T07:57:23Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2026-12-21T07:55:24Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 819 ms | 2026-12-21T07:56:50Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 2473 ms | 2026-12-21T07:58:30Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 720 ms | 2026-12-21T07:58:50Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 615 ms | 2026-12-21T07:59:01Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 572 ms | 2026-12-21T07:59:24Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 387 ms | 2026-12-21T07:59:41Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2026-12-21T07:59:48Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 615 ms | 2026-12-21T08:00:00Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-21T08:00:05Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 393 ms | 2026-12-21T08:00:13Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2026-12-21T08:00:19Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 565 ms | 2026-12-21T08:00:26Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 542 ms | 2026-12-21T08:00:48Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2026-12-21T08:00:54Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2026-12-21T08:01:05Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 776 ms | 2026-12-21T08:01:16Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-21T08:01:30Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-21T08:01:37Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2026-12-21T08:02:05Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-21T08:02:59Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 1390 ms | 2026-12-21T08:02:41Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 386 ms | 2026-12-21T08:03:38Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2026-12-21T08:03:48Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 747 ms | 2026-12-21T08:04:14Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 579 ms | 2026-12-21T08:04:39Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2026-12-21T08:04:52Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2026-12-21T08:04:58Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2026-12-21T08:05:11Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2026-12-21T08:05:26Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-21T08:05:42Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:55:55Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:57:52Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:55:02Z | connection error: ConnectError: All connection attempts failed |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 709 ms | 2026-12-21T07:55:55Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 242 ms | 2026-12-21T07:57:59Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 291 ms | 2026-12-21T07:57:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 284 ms | 2026-12-21T07:58:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:57:00Z | no response within 10s |
| Asharq News | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:59Z | connection error: ConnectError: All connection attempts failed |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:56:11Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 601 ms | 2026-12-21T07:56:50Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2026-12-21T07:58:29Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 209 ms | 2026-12-21T07:57:16Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 387 ms | 2026-12-21T07:55:11Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 166 ms | 2026-12-21T07:57:27Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 65 ms | 2026-12-21T07:56:36Z | 720p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-21T07:58:05Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 423 ms | 2026-12-21T07:58:37Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:31Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2026-12-21T07:58:23Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 24 ms | 2026-12-21T07:54:56Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2026-12-21T07:55:50Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2026-12-21T07:55:50Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-21T07:57:27Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2026-12-21T07:54:40Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 1237 ms | 2026-12-21T07:54:50Z |  |
| Bailen TV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:12Z | no response within 10s |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2026-12-21T07:54:28Z | 1080p |
| Balabol | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:29Z | connection error: ConnectError: All connection attempts failed |
| Balapan | `UNKNOWN` | 4 | 200 | 595 ms | 2026-12-21T07:58:00Z | request budget exhausted |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 407 ms | 2026-12-21T07:54:30Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 384 ms | 2026-12-21T07:56:40Z |  |
| BATV Government TV | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-21T07:58:31Z | HTTP 403 forbidden (could be regional limits or access control) |
| BATV | `UNKNOWN` | 2 | 403 | 12 ms | 2026-12-21T07:57:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2026-12-21T07:57:21Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2026-12-21T07:56:26Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2026-12-21T07:54:32Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 714 ms | 2026-12-21T07:56:37Z | 450p |
| BIG Civic Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:27Z | connection error: ConnectError: All connection attempts failed |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 568 ms | 2026-12-21T07:57:36Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 633 ms | 2026-12-21T07:58:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:55:33Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Kids | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:58:21Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Lifestyle | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:58:41Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2026-12-21T07:57:17Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 67 ms | 2026-12-21T07:57:27Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 51 ms | 2026-12-21T07:58:14Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 925 ms | 2026-12-21T07:57:38Z |  |
| Bonce TV | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2026-12-21T07:55:00Z | 480p |
| Botflix News Network | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:28Z | connection error: ConnectError: All connection attempts failed |
| Botflix Radioo | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:31Z | connection error: ConnectError: All connection attempts failed |
| Botflix TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:46Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2026-12-21T07:58:17Z | 1080p |
| BR Fernsehen Süd | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-21T07:58:42Z | 1080p |
| BTB Info | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:37Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| BTB | `INVALID_STREAM` | 3 | 200 | 393 ms | 2026-12-21T07:56:37Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2026-12-21T07:54:56Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:54:44Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 562 ms | 2026-12-21T07:55:13Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 393 ms | 2026-12-21T07:56:16Z | 720p |
| BX Arts | `UNKNOWN` | 2 | 403 | 19 ms | 2026-12-21T07:58:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| BX Culture | `UNKNOWN` | 2 | 403 | 21 ms | 2026-12-21T07:58:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 910 ms | 2026-12-21T07:57:37Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 71 ms | 2026-12-21T07:56:25Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 8 ms | 2026-12-21T07:59:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 554 ms | 2026-12-21T07:54:24Z |  |
| Canal 5 TV Max | `UNAVAILABLE` | 2 | 404 | 85 ms | 2026-12-21T07:56:39Z | HTTP 404 (stream not found) |
| Canal 51 | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-21T07:55:29Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2026-12-21T07:55:15Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:56:26Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 43 ms | 2026-12-21T07:55:07Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:54:57Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 641 ms | 2026-12-21T07:54:37Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2026-12-21T07:57:36Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2026-12-21T07:56:23Z | no response within 10s |
| Canal Once | `VERIFIED_WORKING` | 5 | 200 | 50 ms | 2026-12-21T07:58:02Z | 1080p |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2026-12-21T07:55:15Z | 360p |
| Canal Pulpo TV | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2026-12-21T07:54:25Z |  |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2026-12-21T07:54:39Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:55:54Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `UNAVAILABLE` | 2 | 404 | 327 ms | 2026-12-21T07:58:02Z | HTTP 404 (stream not found) |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 165 ms | 2026-12-21T07:57:29Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 15 ms | 2026-12-21T07:58:15Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 16 ms | 2026-12-21T07:57:29Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `UNAVAILABLE` | 4 | 200 | 401 ms | 2026-12-21T07:54:51Z | segment: HTTP 404 (stream not found) |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-21T07:58:17Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 292 ms | 2026-12-21T07:57:23Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2026-12-21T07:58:17Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 437 ms | 2026-12-21T07:54:51Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2026-12-21T07:54:51Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 566 ms | 2026-12-21T07:54:52Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2026-12-21T07:54:52Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 71 ms | 2026-12-21T07:54:52Z |  |
| Chamber TV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:58:01Z | no response within 10s |
| Channel 7 | `GEO_RESTRICTED` | 2 | 403 | 19 ms | 2026-12-21T07:57:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 208 ms | 2026-12-21T07:55:45Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 985 ms | 2026-12-21T07:55:37Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 167 ms | 2026-12-21T07:58:15Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 2660 ms | 2026-12-21T07:57:02Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2026-12-21T07:54:52Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-21T07:57:10Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:58:23Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 99 ms | 2026-12-21T07:54:36Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 362 ms | 2026-12-21T07:54:39Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNKNOWN` | 2 | 403 | 11 ms | 2026-12-21T07:57:29Z | HTTP 403 forbidden (could be regional limits or access control) |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 455 ms | 2026-12-21T07:54:31Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2026-12-21T07:55:32Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 20 ms | 2026-12-21T07:54:40Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 22 ms | 2026-12-21T07:58:16Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 41 ms | 2026-12-21T07:58:39Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 171 ms | 2026-12-21T07:58:50Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 9 ms | 2026-12-21T07:59:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 367 ms | 2026-12-21T07:55:15Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2026-12-21T07:58:15Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-21T07:57:29Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `UNKNOWN` | 2 | 403 | 18 ms | 2026-12-21T07:58:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 395 ms | 2026-12-21T07:58:20Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 338 ms | 2026-12-21T07:58:42Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 385 ms | 2026-12-21T07:58:52Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 425 ms | 2026-12-21T07:58:58Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 327 ms | 2026-12-21T07:59:05Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 331 ms | 2026-12-21T07:56:20Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:45Z | connection error: ConnectError: All connection attempts failed |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2026-12-21T07:57:29Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 72 ms | 2026-12-21T07:58:32Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 92 ms | 2026-12-21T07:58:48Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:54:28Z | connection error: ConnectError: All connection attempts failed |
| CTB Perth Movies Channel | `TIMEOUT` | 2 | – | – | 2026-12-21T07:54:28Z | no response within 10s |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 435 ms | 2026-12-21T07:54:36Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2026-12-21T07:54:32Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2026-12-21T07:57:00Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-21T07:56:51Z |  |
| Das Erste | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:48Z | connection error: ConnectError: All connection attempts failed |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2026-12-21T07:55:02Z | 1080p |
| DBS TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:10Z | connection error: ConnectError: All connection attempts failed |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2026-12-21T07:57:30Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2026-12-21T07:58:32Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 900 ms | 2026-12-21T07:55:33Z |  |
| Detroit Channel 10 | `UNKNOWN` | 2 | 403 | 163 ms | 2026-12-21T07:57:30Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 21 | `UNKNOWN` | 2 | 403 | 18 ms | 2026-12-21T07:58:31Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 22 | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-21T07:58:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 68 | `UNKNOWN` | 2 | 403 | 25 ms | 2026-12-21T07:58:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 698 ms | 2026-12-21T07:54:33Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 65 ms | 2026-12-21T07:58:47Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2026-12-21T07:58:55Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 1043 ms | 2026-12-21T07:57:02Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-21T07:58:30Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 809 ms | 2026-12-21T07:58:50Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 800 ms | 2026-12-21T07:59:02Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 793 ms | 2026-12-21T07:59:10Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 1277 ms | 2026-12-21T07:59:20Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 796 ms | 2026-12-21T07:59:30Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 804 ms | 2026-12-21T07:59:38Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-21T07:59:47Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 803 ms | 2026-12-21T07:59:56Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 768 ms | 2026-12-21T08:00:04Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 790 ms | 2026-12-21T08:00:12Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 799 ms | 2026-12-21T08:00:21Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 791 ms | 2026-12-21T08:00:30Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 804 ms | 2026-12-21T08:00:38Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1141 ms | 2026-12-21T07:54:53Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2026-12-21T07:56:41Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2026-12-21T07:54:41Z | 1080p |
| DR1 | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2026-12-21T07:57:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| DT Play | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-21T07:54:36Z |  |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 493 ms | 2026-12-21T07:56:36Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 708 ms | 2026-12-21T07:57:25Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2026-12-21T07:56:22Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-21T07:57:47Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2026-12-21T07:57:46Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2026-12-21T07:57:47Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 1266 ms | 2026-12-21T07:55:57Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 700 ms | 2026-12-21T07:58:23Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 718 ms | 2026-12-21T07:55:59Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 677 ms | 2026-12-21T07:58:24Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 677 ms | 2026-12-21T07:59:12Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 704 ms | 2026-12-21T07:58:46Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 687 ms | 2026-12-21T07:59:05Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 693 ms | 2026-12-21T07:58:58Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2026-12-21T07:56:32Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2026-12-21T07:57:10Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2026-12-21T07:57:10Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 21 ms | 2026-12-21T07:58:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 63 ms | 2026-12-21T07:55:08Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2026-12-21T07:55:17Z | 1080p |
| eldo.TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:13Z | connection error: ConnectError: All connection attempts failed |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 611 ms | 2026-12-21T07:55:00Z | 288p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-21T07:57:44Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2026-12-21T07:57:05Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 401 ms | 2026-12-21T07:56:41Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 104 ms | 2026-12-21T07:58:55Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2026-12-21T07:57:52Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2026-12-21T07:58:36Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2026-12-21T07:58:18Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2026-12-21T07:55:10Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 598 ms | 2026-12-21T07:58:42Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2026-12-21T07:58:43Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 221 ms | 2026-12-21T07:58:53Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-21T07:59:00Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 329 ms | 2026-12-21T07:59:19Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2026-12-21T07:59:24Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2026-12-21T07:59:10Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2026-12-21T07:58:21Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-21T07:59:15Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2026-12-21T07:55:24Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 151 ms | 2026-12-21T07:59:06Z | 720p |
| Farra Play | `UNAVAILABLE` | 2 | 404 | 90 ms | 2026-12-21T07:56:40Z | HTTP 404 (stream not found) |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2026-12-21T07:54:23Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:03Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 209 ms | 2026-12-21T07:57:30Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2026-12-21T07:58:14Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 426 ms | 2026-12-21T07:58:26Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 94 ms | 2026-12-21T07:57:50Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:33Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 375 ms | 2026-12-21T07:56:25Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2026-12-21T07:57:30Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2026-12-21T07:57:30Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2026-12-21T07:58:56Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 138 ms | 2026-12-21T07:57:52Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2026-12-21T07:58:49Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 463 ms | 2026-12-21T07:58:35Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 591 ms | 2026-12-21T07:56:32Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 667 ms | 2026-12-21T07:54:27Z |  |
| Fun Vision | `UNAVAILABLE` | 3 | 200 | 655 ms | 2026-12-21T07:57:38Z | variant playlist: HTTP 404 (stream not found) |
| FX 1 | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:50Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2026-12-21T07:55:51Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2026-12-21T07:56:25Z | 720p |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 91 ms | 2026-12-21T07:57:50Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2026-12-21T07:57:30Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2026-12-21T07:58:35Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2026-12-21T07:59:00Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:19Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-21T07:55:17Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2026-12-21T07:56:52Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 692 ms | 2026-12-21T07:56:52Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2026-12-21T07:57:12Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 895 ms | 2026-12-21T07:54:54Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 704 ms | 2026-12-21T07:55:37Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 925 ms | 2026-12-21T07:54:54Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2026-12-21T07:58:11Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 832 ms | 2026-12-21T07:54:42Z | 720p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:54:54Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| Harbin Movie Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:58:17Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:54:34Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNKNOWN` | 2 | 403 | 16 ms | 2026-12-21T07:58:15Z | HTTP 403 forbidden (could be regional limits or access control) |
| HKTV | `GEO_RESTRICTED` | 2 | 403 | 17 ms | 2026-12-21T07:57:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 906 ms | 2026-12-21T07:55:59Z | 352p |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 919 ms | 2026-12-21T07:55:59Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1271 ms | 2026-12-21T07:55:59Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:56:01Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1030 ms | 2026-12-21T07:56:01Z | 720p |
| HLDG-DTV | `UNKNOWN` | 2 | 403 | 794 ms | 2026-12-21T07:56:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 890 ms | 2026-12-21T07:56:04Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 899 ms | 2026-12-21T07:56:06Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 693 ms | 2026-12-21T07:56:06Z |  |
| HOY TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:54Z | connection error: ConnectError: All connection attempts failed |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-21T07:56:33Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-21T07:55:17Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 1186 ms | 2026-12-21T07:54:54Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2026-12-21T07:56:42Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 442 ms | 2026-12-21T07:55:00Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 410 ms | 2026-12-21T07:57:19Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1270 ms | 2026-12-21T07:55:39Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 54 ms | 2026-12-21T07:55:29Z |  |
| ICONE TV | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2026-12-21T07:54:35Z |  |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:54:28Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2026-12-21T07:57:25Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2026-12-21T07:57:12Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 189 ms | 2026-12-21T07:55:29Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2026-12-21T07:56:43Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 338 ms | 2026-12-21T07:58:29Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2026-12-21T07:57:55Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-21T07:55:40Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-21T07:55:17Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 452 ms | 2026-12-21T07:56:44Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 671 ms | 2026-12-21T07:55:28Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2026-12-21T07:57:26Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:58:41Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 877 ms | 2026-12-21T07:57:19Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2026-12-21T07:56:52Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:58:50Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:58:56Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2026-12-21T07:54:25Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 318 ms | 2026-12-21T07:58:44Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2026-12-21T07:55:01Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 981 ms | 2026-12-21T07:54:54Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2026-12-21T07:56:27Z |  |
| Jingmen Comprehensive News Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:54:54Z | connection error: ConnectError: All connection attempts failed |
| Jogja TV | `VERIFIED_WORKING` | 5 | 200 | 907 ms | 2026-12-21T07:55:33Z |  |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-21T07:55:53Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 253 ms | 2026-12-21T07:54:57Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 197 ms | 2026-12-21T07:55:55Z |  |
| Kan 11 | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:54Z | connection error: ConnectError: All connection attempts failed |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:54:31Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 605 ms | 2026-12-21T07:58:11Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 341 ms | 2026-12-21T07:56:21Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 437 ms | 2026-12-21T07:56:44Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-21T07:57:21Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2026-12-21T07:57:56Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:54:50Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2026-12-21T07:57:49Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 109 ms | 2026-12-21T07:54:39Z |  |
| Kriti TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:52Z | connection error: ConnectError: All connection attempts failed |
| KTK | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:08Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 923 ms | 2026-12-21T07:56:07Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 544 ms | 2026-12-21T07:57:22Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 136 ms | 2026-12-21T07:57:13Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 948 ms | 2026-12-21T07:57:52Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 17 ms | 2026-12-21T07:59:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2026-12-21T07:58:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2026-12-21T07:58:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 12 ms | 2026-12-21T07:59:06Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 7 ms | 2026-12-21T07:55:18Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-21T07:58:19Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 27 ms | 2026-12-21T07:57:52Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 199 ms | 2026-12-21T07:56:33Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2026-12-21T07:58:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| Laboral TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:54:39Z | DNS resolution failed for tv.laboralsst.com.br: [Errno -2] Name or service not known |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 168 ms | 2026-12-21T07:57:31Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 1193 ms | 2026-12-21T07:57:37Z | 1080p |
| Larivision TV | `VERIFIED_WORKING` | 5 | 200 | 75 ms | 2026-12-21T07:55:09Z |  |
| Laura Dave Media TV | `UNAVAILABLE` | 4 | 200 | 528 ms | 2026-12-21T07:54:50Z | segment: HTTP 404 (stream not found) |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 32 ms | 2026-12-21T07:57:31Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `UNAVAILABLE` | 3 | 200 | 129 ms | 2026-12-21T07:55:25Z | connection error: ConnectError |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:01Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2026-12-21T07:55:29Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 319 ms | 2026-12-21T07:54:45Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 193 ms | 2026-12-21T07:57:31Z | HTTP 404 (stream not found) |
| LIVExLIVE | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:32Z | connection error: ConnectError: All connection attempts failed |
| Love TV | `UNAVAILABLE` | 2 | 404 | 318 ms | 2026-12-21T07:58:51Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-21T07:56:12Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2026-12-21T07:58:24Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2026-12-21T07:58:44Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2026-12-21T07:58:55Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2026-12-21T07:58:58Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:56:13Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2026-12-21T07:58:01Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 409 ms | 2026-12-21T07:55:09Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-21T07:56:14Z | 720p |
| M-Net HD | `UNAVAILABLE` | 2 | 500 | 446 ms | 2026-12-21T07:56:21Z | HTTP 500 (server error) |
| M-Net Info | `UNAVAILABLE` | 2 | 500 | 332 ms | 2026-12-21T07:58:26Z | HTTP 500 (server error) |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 282 ms | 2026-12-21T07:56:21Z | unexpected content type text/html |
| M-Net Sport | `UNAVAILABLE` | 2 | 500 | 341 ms | 2026-12-21T07:58:44Z | HTTP 500 (server error) |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2026-12-21T07:56:24Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-21T07:55:18Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-21T07:55:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2026-12-21T07:54:30Z | 1080p |
| Maxima TV | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2026-12-21T07:57:36Z |  |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 182 ms | 2026-12-21T07:54:39Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2026-12-21T07:57:02Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 270 ms | 2026-12-21T07:57:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 285 ms | 2026-12-21T07:57:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 281 ms | 2026-12-21T07:57:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 60 ms | 2026-12-21T07:54:25Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2026-12-21T07:55:51Z |  |
| Metaleitor TV | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2026-12-21T07:58:15Z |  |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 548 ms | 2026-12-21T07:54:43Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2026-12-21T07:56:34Z |  |
| Mir Belogorya | `VERIFIED_WORKING` | 5 | 200 | 449 ms | 2026-12-21T07:56:53Z | 1080p |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 838 ms | 2026-12-21T07:56:22Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 1160 ms | 2026-12-21T07:58:27Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 701 ms | 2026-12-21T07:58:48Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 696 ms | 2026-12-21T07:58:58Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2026-12-21T07:57:13Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 587 ms | 2026-12-21T07:56:16Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 449 ms | 2026-12-21T07:58:26Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 710 ms | 2026-12-21T07:56:17Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 295 ms | 2026-12-21T07:54:57Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-21T07:56:16Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 483 ms | 2026-12-21T07:55:32Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-21T07:57:05Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 820 ms | 2026-12-21T07:55:58Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-21T07:57:32Z |  |
| MTV Guyana | `UNAVAILABLE` | 2 | 404 | 240 ms | 2026-12-21T07:55:28Z | HTTP 404 (stream not found) |
| Nanduti | `UNKNOWN` | 2 | 403 | 159 ms | 2026-12-21T07:56:40Z | HTTP 403 forbidden (could be regional limits or access control) |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 686 ms | 2026-12-21T07:56:53Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 494 ms | 2026-12-21T07:55:22Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-21T07:58:56Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 379 ms | 2026-12-21T07:56:44Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2026-12-21T07:57:32Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 195 ms | 2026-12-21T07:58:33Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2026-12-21T07:58:48Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2026-12-21T07:57:32Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2026-12-21T07:55:22Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2026-12-21T07:55:03Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2026-12-21T07:58:18Z | 1080p |
| NDR Fernsehen Niedersachsen | `VERIFIED_WORKING` | 5 | 200 | 338 ms | 2026-12-21T07:58:42Z | 1080p |
| NDR Fernsehen Schleswig-Holstein | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-21T07:58:53Z | 1080p |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 18 ms | 2026-12-21T07:57:55Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 18 ms | 2026-12-21T07:57:55Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 829 ms | 2026-12-21T07:58:17Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 483 ms | 2026-12-21T07:54:55Z |  |
| Nevskiy | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:45Z | connection error: ConnectError: All connection attempts failed |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2026-12-21T07:54:23Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 1476 ms | 2026-12-21T07:56:25Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 569 ms | 2026-12-21T07:57:58Z | 720p |
| NickOnline | `INVALID_STREAM` | 3 | 218 | 183 ms | 2026-12-21T07:54:39Z | manifest: body does not start with #EXTM3U |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 764 ms | 2026-12-21T07:55:22Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2026-12-21T07:57:50Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 285 ms | 2026-12-21T07:54:36Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 665 ms | 2026-12-21T07:56:47Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 34 ms | 2026-12-21T07:58:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2026-12-21T07:55:05Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2026-12-21T07:58:33Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2026-12-21T07:58:48Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2026-12-21T07:58:56Z |  |
| NTD TV | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2026-12-21T07:57:32Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 21 ms | 2026-12-21T07:57:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 34 ms | 2026-12-21T07:58:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-21T07:58:30Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 27 ms | 2026-12-21T07:58:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2026-12-21T07:55:18Z | 1080p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2026-12-21T07:55:19Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2026-12-21T07:55:06Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 404 ms | 2026-12-21T07:55:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 400 ms | 2026-12-21T07:58:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 1366 ms | 2026-12-21T07:55:41Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2026-12-21T07:56:35Z | 1080p |
| ONE | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:50Z | connection error: ConnectError: All connection attempts failed |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 190 ms | 2026-12-21T07:58:56Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2026-12-21T07:57:19Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 715 ms | 2026-12-21T07:54:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 558 ms | 2026-12-21T07:54:22Z | 720p |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 451 ms | 2026-12-21T07:54:22Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2026-12-21T07:54:45Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 857 ms | 2026-12-21T07:56:07Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 357 ms | 2026-12-21T07:55:51Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 604 ms | 2026-12-21T07:56:10Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 653 ms | 2026-12-21T07:55:27Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2026-12-21T07:57:33Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-21T07:54:42Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 620 ms | 2026-12-21T07:56:40Z | 1080p |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 266 ms | 2026-12-21T07:58:17Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 343 ms | 2026-12-21T07:55:35Z |  |
| PBS Kids Alaska | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:55Z | connection error: ConnectError: All connection attempts failed |
| PBS Kids Hawaii | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:59Z | connection error: ConnectError: All connection attempts failed |
| PBS Kids Mountain | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:32Z | connection error: ConnectError: All connection attempts failed |
| PBS Kids Pacific | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:47Z | connection error: ConnectError: All connection attempts failed |
| PBS Kids | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:33Z | connection error: ConnectError: All connection attempts failed |
| PBS | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:33Z | connection error: ConnectError: All connection attempts failed |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 686 ms | 2026-12-21T07:55:54Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2026-12-21T07:58:23Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2026-12-21T07:58:44Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2026-12-21T07:57:20Z | no response within 10s |
| Perviy otdel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:53Z | connection error: ConnectError: All connection attempts failed |
| Pes | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:58Z | connection error: ConnectError: All connection attempts failed |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 275 ms | 2026-12-21T07:57:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:53Z | connection error: ConnectError: All connection attempts failed |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 137 ms | 2026-12-21T07:54:22Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 825 ms | 2026-12-21T07:55:01Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 878 ms | 2026-12-21T07:57:13Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 900 ms | 2026-12-21T07:58:31Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 873 ms | 2026-12-21T07:58:50Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 856 ms | 2026-12-21T07:58:59Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 851 ms | 2026-12-21T07:59:07Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 897 ms | 2026-12-21T07:59:13Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 838 ms | 2026-12-21T07:59:22Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 374 ms | 2026-12-21T07:55:55Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2026-12-21T07:55:41Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 458 ms | 2026-12-21T07:56:17Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:17Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 466 ms | 2026-12-21T07:58:04Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 558 ms | 2026-12-21T07:58:37Z | 1080p |
| Qatar Television The Holy Quran | `UNAVAILABLE` | 2 | 404 | 338 ms | 2026-12-21T07:58:50Z | HTTP 404 (stream not found) |
| Qmusic | `VERIFIED_WORKING` | 5 | 200 | 414 ms | 2026-12-21T07:56:28Z | 1080p |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2026-12-21T07:56:09Z | no response within 10s |
| QPVN | `VERIFIED_WORKING` | 5 | 200 | 1403 ms | 2026-12-21T07:57:37Z | 1080p |
| QTV Gambia | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:27Z | no response within 10s |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2026-12-21T07:57:02Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 11 ms | 2026-12-21T07:58:56Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2026-12-21T07:56:28Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 219 ms | 2026-12-21T07:55:29Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2026-12-21T07:55:54Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2026-12-21T07:54:46Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2026-12-21T07:56:29Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-21T07:56:37Z | 1080p |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 157 ms | 2026-12-21T07:59:10Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 233 ms | 2026-12-21T07:58:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 166 ms | 2026-12-21T07:55:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 268 ms | 2026-12-21T07:55:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 170 ms | 2026-12-21T07:58:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 192 ms | 2026-12-21T07:58:23Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 209 ms | 2026-12-21T07:59:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 29 ms | 2026-12-21T07:57:57Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 148 ms | 2026-12-21T07:59:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 165 ms | 2026-12-21T07:59:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 172 ms | 2026-12-21T07:59:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 286 ms | 2026-12-21T07:58:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 165 ms | 2026-12-21T07:59:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:32Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 121 ms | 2026-12-21T07:57:33Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 275 ms | 2026-12-21T07:57:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 279 ms | 2026-12-21T07:57:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `VERIFIED_WORKING` | 5 | 200 | 572 ms | 2026-12-21T07:56:53Z | 576p |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 227 ms | 2026-12-21T07:57:34Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2026-12-21T07:56:44Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 146 ms | 2026-12-21T07:54:22Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 675 ms | 2026-12-21T07:57:49Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 955 ms | 2026-12-21T07:55:27Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 13 ms | 2026-12-21T07:58:59Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 338 ms | 2026-12-21T07:59:04Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 672 ms | 2026-12-21T07:57:54Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 81 ms | 2026-12-21T07:57:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 153 ms | 2026-12-21T07:56:14Z | 1080p |
| RTL Tele Letzebuerg | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2026-12-21T07:56:16Z | 1080p |
| RTL Web Radio TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:16Z | connection error: ConnectError: All connection attempts failed |
| RTL Zwee | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2026-12-21T07:58:25Z | 1080p |
| RTM+ | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:02Z | no response within 10s |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2026-12-21T07:54:31Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2026-12-21T07:54:32Z | 480p |
| RTRS plus | `UNKNOWN` | 3 | 200 | 585 ms | 2026-12-21T07:54:29Z | variant playlist: HTTP 403 forbidden (could be regional limits or access control) |
| RTRS TV | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2026-12-21T07:54:29Z |  |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2026-12-21T07:56:29Z | 1080p |
| RTV Noord | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2026-12-21T07:58:03Z | 1080p |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-21T07:56:47Z |  |
| RTV Utrecht | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:03Z | connection error: ConnectError: All connection attempts failed |
| RTV Zenica | `UNAVAILABLE` | 2 | 404 | 316 ms | 2026-12-21T07:54:30Z | HTTP 404 (stream not found) |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 424 ms | 2026-12-21T07:56:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2026-12-21T07:55:46Z | 1080p |
| S4C | `GEO_RESTRICTED` | 2 | 403 | 19 ms | 2026-12-21T07:58:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 861 ms | 2026-12-21T07:55:34Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2026-12-21T07:56:54Z | 1080p |
| Samarra TV | `VERIFIED_WORKING` | 5 | 200 | 309 ms | 2026-12-21T07:55:47Z | 576p |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 889 ms | 2026-12-21T07:57:55Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 965 ms | 2026-12-21T07:58:36Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 219 ms | 2026-12-21T07:54:43Z |  |
| Señal Colombia | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2026-12-21T07:57:45Z |  |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2026-12-21T07:57:57Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 659 ms | 2026-12-21T07:56:44Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 400 ms | 2026-12-21T07:54:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 151 ms | 2026-12-21T07:57:34Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:54:22Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 327 ms | 2026-12-21T07:55:49Z | 1080p |
| Shandong TV Life Channel | `GEO_RESTRICTED` | 2 | 403 | 7 ms | 2026-12-21T07:54:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shandong TV Qilu Channel | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2026-12-21T07:58:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 569 ms | 2026-12-21T07:56:55Z | 1080p |
| Shef | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:59:04Z | connection error: ConnectError: All connection attempts failed |
| Sheffield Live TV | `UNAVAILABLE` | 2 | 404 | 284 ms | 2026-12-21T07:57:26Z | HTTP 404 (stream not found) |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 411 ms | 2026-12-21T07:55:30Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 254 ms | 2026-12-21T07:54:28Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 636 ms | 2026-12-21T07:55:00Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 828 ms | 2026-12-21T07:57:20Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 675 ms | 2026-12-21T07:58:17Z |  |
| Skoraya pomoshch | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:59:06Z | connection error: ConnectError: All connection attempts failed |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2026-12-21T07:54:22Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 129 ms | 2026-12-21T07:54:22Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 76 ms | 2026-12-21T07:57:17Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 711 ms | 2026-12-21T07:55:52Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-21T07:54:46Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2026-12-21T07:55:27Z |  |
| Sonovision | `UNAVAILABLE` | 2 | 404 | 297 ms | 2026-12-21T07:55:09Z | HTTP 404 (stream not found) |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-21T07:59:04Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:13Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNKNOWN` | 2 | 403 | 11 ms | 2026-12-21T07:58:15Z | HTTP 403 forbidden (could be regional limits or access control) |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2026-12-21T07:57:53Z |  |
| Stingray Classica | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2026-12-21T07:54:43Z | 1080p |
| Stingray DJAZZ | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2026-12-21T07:58:16Z | 1080p |
| Stingray Everything '80s | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2026-12-21T07:58:40Z | 1080p |
| Stingray Hit List | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2026-12-21T07:58:51Z | 1080p |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-21T07:58:58Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 52 ms | 2026-12-21T07:59:05Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 44 ms | 2026-12-21T07:59:07Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 20 ms | 2026-12-21T07:59:10Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 26 ms | 2026-12-21T07:59:13Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 60 ms | 2026-12-21T07:59:17Z | 1080p |
| Stingray The Spa | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2026-12-21T07:59:20Z | 1080p |
| Stingray Today's K-Pop | `VERIFIED_WORKING` | 5 | 200 | 70 ms | 2026-12-21T07:59:23Z | 1080p |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1610 ms | 2026-12-21T07:57:03Z | 1080p |
| Streekstad Central | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:30Z | connection error: ConnectError: All connection attempts failed |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 266 ms | 2026-12-21T07:58:41Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2026-12-21T07:58:16Z |  |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2026-12-21T07:58:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 17 ms | 2026-12-21T07:58:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2026-12-21T07:58:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:54:27Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV Australian | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:15Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV European | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:37Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 276 ms | 2026-12-21T07:57:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 274 ms | 2026-12-21T07:57:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2026-12-21T07:59:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 596 ms | 2026-12-21T07:54:25Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 446 ms | 2026-12-21T07:57:47Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 188 ms | 2026-12-21T07:56:11Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 1259 ms | 2026-12-21T07:57:36Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-21T07:58:22Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 256 ms | 2026-12-21T07:58:44Z | 720p |
| TBCN | `UNKNOWN` | 2 | 403 | 13 ms | 2026-12-21T07:57:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 1298 ms | 2026-12-21T07:56:07Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2026-12-21T07:56:47Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2026-12-21T07:58:28Z | no response within 10s |
| TDM Information | `TIMEOUT` | 2 | – | – | 2026-12-21T07:58:55Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2026-12-21T08:00:02Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2026-12-21T07:59:16Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2026-12-21T07:59:39Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-21T07:55:20Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2026-12-21T07:56:45Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 566 ms | 2026-12-21T07:56:46Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 197 ms | 2026-12-21T07:55:29Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2026-12-21T07:59:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:55:26Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2026-12-21T07:57:20Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:35Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 14 ms | 2026-12-21T07:57:51Z | HTTP 400 |
| TeleMia Extra | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2026-12-21T07:58:23Z |  |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2026-12-21T07:55:54Z |  |
| Telemotril | `UNAVAILABLE` | 2 | 404 | 342 ms | 2026-12-21T07:55:20Z | HTTP 404 (stream not found) |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 735 ms | 2026-12-21T07:55:54Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2026-12-21T07:57:35Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2026-12-21T07:54:30Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 545 ms | 2026-12-21T07:56:38Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-21T07:56:46Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2026-12-21T07:56:18Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:55:54Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2026-12-21T07:57:14Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 922 ms | 2026-12-21T07:57:38Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 738 ms | 2026-12-21T07:57:03Z | 1080p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2026-12-21T07:58:38Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 665 ms | 2026-12-21T07:55:42Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 784 ms | 2026-12-21T07:55:33Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2026-12-21T07:55:21Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 301 ms | 2026-12-21T07:58:35Z | HTTP 401 (authentication required) |
| TJK TV | `VERIFIED_WORKING` | 5 | 200 | 819 ms | 2026-12-21T07:57:15Z | 1080p |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 195 ms | 2026-12-21T07:55:27Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2026-12-21T07:58:24Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 27 ms | 2026-12-21T07:58:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 693 ms | 2026-12-21T07:57:04Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2026-12-21T07:56:22Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 743 ms | 2026-12-21T07:58:23Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-21T07:56:35Z | 1080p |
| TRT 1 | `VERIFIED_WORKING` | 5 | 200 | 441 ms | 2026-12-21T07:58:09Z | 1440p |
| TRT 2 | `UNAVAILABLE` | 4 | 200 | 415 ms | 2026-12-21T07:58:11Z | segment: HTTP 404 (stream not found) |
| TRT Arabi | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:11Z | connection error: ConnectError: All connection attempts failed |
| TRT Avaz | `UNAVAILABLE` | 4 | 200 | 148 ms | 2026-12-21T07:58:11Z | segment: HTTP 404 (stream not found) |
| TRT Belgesel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:10Z | connection error: ConnectError: All connection attempts failed |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-21T07:58:10Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 461 ms | 2026-12-21T07:58:11Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 299 ms | 2026-12-21T07:58:11Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:12Z | connection error: ConnectError: All connection attempts failed |
| TRT Haber | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:09Z | connection error: ConnectError: All connection attempts failed |
| TRT Kurdî | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:12Z | connection error: ConnectError: All connection attempts failed |
| TRT Müzik | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:10Z | connection error: ConnectError: All connection attempts failed |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2026-12-21T07:58:11Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:13Z | connection error: ConnectError: All connection attempts failed |
| TRT World | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:09Z | connection error: ConnectError: All connection attempts failed |
| TSV | `UNKNOWN` | 2 | 403 | 974 ms | 2026-12-21T07:56:19Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2026-12-21T07:57:15Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2026-12-21T07:55:06Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 657 ms | 2026-12-21T07:57:38Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 33 ms | 2026-12-21T07:56:23Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:54:40Z | no response within 10s |
| TV Câmara | `VERIFIED_WORKING` | 5 | 200 | 576 ms | 2026-12-21T07:57:39Z | 1080p |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 528 ms | 2026-12-21T07:55:09Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2026-12-21T07:54:39Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 532 ms | 2026-12-21T07:57:16Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 409 ms | 2026-12-21T07:56:48Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2026-12-21T07:55:10Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 364 ms | 2026-12-21T07:57:01Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 733 ms | 2026-12-21T07:56:23Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2026-12-21T07:56:49Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2026-12-21T07:56:57Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 169 ms | 2026-12-21T07:56:30Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 443 ms | 2026-12-21T07:54:46Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2026-12-21T07:54:31Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 613 ms | 2026-12-21T07:57:41Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:54:25Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2026-12-21T07:56:58Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2026-12-21T07:57:56Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2026-12-21T07:57:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 29 ms | 2026-12-21T07:55:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 36 ms | 2026-12-21T07:58:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2026-12-21T07:58:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 29 ms | 2026-12-21T07:58:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2026-12-21T07:58:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2026-12-21T07:58:59Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 525 ms | 2026-12-21T07:57:20Z | HTTP 404 (stream not found) |
| TVC Benin | `VERIFIED_WORKING` | 5 | 200 | 45 ms | 2026-12-21T07:54:35Z | 720p |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 305 ms | 2026-12-21T07:58:01Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 299 ms | 2026-12-21T07:58:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 308 ms | 2026-12-21T07:58:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2026-12-21T07:58:02Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2026-12-21T07:58:19Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 376 ms | 2026-12-21T07:58:41Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 803 ms | 2026-12-21T07:59:05Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 372 ms | 2026-12-21T07:58:51Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 735 ms | 2026-12-21T07:57:45Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2026-12-21T07:58:57Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2026-12-21T07:56:39Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 387 ms | 2026-12-21T07:56:39Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 3441 ms | 2026-12-21T07:55:34Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2026-12-21T07:54:40Z |  |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 1199 ms | 2026-12-21T07:56:24Z |  |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 413 ms | 2026-12-21T07:58:20Z | 720p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2026-12-21T07:58:05Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2026-12-21T07:58:05Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2026-12-21T07:58:06Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 253 ms | 2026-12-21T07:58:07Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-21T07:58:08Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2026-12-21T07:58:07Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2026-12-21T07:58:07Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 244 ms | 2026-12-21T07:58:01Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 266 ms | 2026-12-21T07:58:08Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 270 ms | 2026-12-21T07:58:08Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2026-12-21T07:57:54Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 499 ms | 2026-12-21T07:58:37Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 304 ms | 2026-12-21T07:56:30Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 502 ms | 2026-12-21T07:58:28Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 433 ms | 2026-12-21T07:58:46Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `UNKNOWN` | 4 | 200 | 397 ms | 2026-12-21T07:58:54Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 487 ms | 2026-12-21T07:59:00Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 363 ms | 2026-12-21T07:59:05Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 361 ms | 2026-12-21T07:59:07Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 410 ms | 2026-12-21T07:59:09Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 410 ms | 2026-12-21T07:59:12Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2026-12-21T07:56:31Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 372 ms | 2026-12-21T07:59:14Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 343 ms | 2026-12-21T07:59:17Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 375 ms | 2026-12-21T07:54:48Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2026-12-21T07:56:09Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 61 ms | 2026-12-21T07:56:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 145 ms | 2026-12-21T07:57:58Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:23Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 1223 ms | 2026-12-21T07:56:57Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 557 ms | 2026-12-21T07:56:19Z | 1080p |
| UTV | `TIMEOUT` | 2 | – | – | 2026-12-21T07:55:10Z | no response within 10s |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-21T07:55:10Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2026-12-21T07:58:18Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2026-12-21T07:58:41Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2026-12-21T07:58:52Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2026-12-21T07:55:22Z |  |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 886 ms | 2026-12-21T07:56:16Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 585 ms | 2026-12-21T07:55:53Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 635 ms | 2026-12-21T07:55:42Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:56:58Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2026-12-21T07:56:20Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 839 ms | 2026-12-21T07:57:53Z | 720p |
| VSCTV | `UNKNOWN` | 2 | 403 | 14 ms | 2026-12-21T07:57:35Z | HTTP 403 forbidden (could be regional limits or access control) |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 771 ms | 2026-12-21T07:56:32Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2026-12-21T07:54:49Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 847 ms | 2026-12-21T07:55:43Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 222 ms | 2026-12-21T07:57:35Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 375 ms | 2026-12-21T07:57:49Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:35Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2026-12-21T07:58:47Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 62 ms | 2026-12-21T07:58:56Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 186 ms | 2026-12-21T07:58:31Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2026-12-21T07:59:02Z | 720p |
| World Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:58:14Z | connection error: ConnectError: All connection attempts failed |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 249 ms | 2026-12-21T07:57:35Z | unsafe URL in manifest: port 3594 not allowed |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2026-12-21T07:54:24Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2026-12-21T07:58:48Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 69 ms | 2026-12-21T07:57:52Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2026-12-21T07:58:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2026-12-21T07:55:07Z | 720p |
| YourTime TV | `INVALID_STREAM` | 3 | 200 | 342 ms | 2026-12-21T07:55:53Z | unexpected content type text/html |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2026-12-21T07:59:08Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 88 ms | 2026-12-21T07:59:11Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2026-12-21T07:57:21Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-21T07:57:16Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 980 ms | 2026-12-21T07:55:43Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 912 ms | 2026-12-21T07:58:22Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 916 ms | 2026-12-21T07:58:46Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 288 ms | 2026-12-21T07:57:48Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `GEO_RESTRICTED` | 2 | 403 | 279 ms | 2026-12-21T07:57:48Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 276 ms | 2026-12-21T07:57:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `VERIFIED_WORKING` | 5 | 200 | 48 ms | 2026-12-21T07:59:26Z | 1080p |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 410 ms | 2026-12-21T07:56:32Z | HTTP 404 (stream not found) |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 922 ms | 2026-12-21T07:58:58Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 197 ms | 2026-12-21T07:56:23Z |  |

## Changes since the previous run

Compared with the run at 2026-12-20T22:30:29Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 1 |
| Channels updated (metadata or URL) | 2 |
| Duplicates removed | 0 |
| Newly failing | 6 |
| Newly quarantined | 5 |
| Restored (verified again after quarantine) | 4 |
| Removed from publication | 0 |

Published 670 · verified playlist 575 · quarantined 179 · pending authorization 5 · integrity OK. Details: `reports/changes.md`.

Tiers: official 670 (575 verified) · community 4019 verified / 398 untested · free VOD 9940 items.

**Needs attention:**

- 5 channel(s) newly quarantined (failing repeatedly)
