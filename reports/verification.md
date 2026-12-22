# Verification report

- Run: `run-20261222T175845Z`
- Started: 2026-12-22T17:58:45Z (UTC) · Finished: 2026-12-22T18:08:32Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 863

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 2 |
| `GEO_RESTRICTED` | 53 |
| `INVALID_STREAM` | 15 |
| `TIMEOUT` | 35 |
| `UNAVAILABLE` | 186 |
| `UNKNOWN` | 47 |
| `VERIFIED_WORKING` | 525 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:01:21Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 35 ms | 2026-12-22T18:00:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 27 ms | 2026-12-22T17:59:43Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 27 ms | 2026-12-22T18:03:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 446 ms | 2026-12-22T18:00:18Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 438 ms | 2026-12-22T17:59:43Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 493 ms | 2026-12-22T18:01:32Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 634 ms | 2026-12-22T18:02:03Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2026-12-22T18:03:15Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 609 ms | 2026-12-22T18:03:35Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 571 ms | 2026-12-22T18:03:41Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 521 ms | 2026-12-22T18:03:48Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2026-12-22T18:03:55Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2026-12-22T18:03:59Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 169 ms | 2026-12-22T18:04:05Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2026-12-22T18:04:11Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 173 ms | 2026-12-22T18:04:17Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2026-12-22T18:02:30Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 34 ms | 2026-12-22T18:02:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 251 ms | 2026-12-22T18:03:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 38 ms | 2026-12-22T18:03:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 975 ms | 2026-12-22T18:02:31Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2026-12-22T18:03:22Z | 1080p |
| 3sat | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:27Z | connection error: ConnectError: All connection attempts failed |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 443 ms | 2026-12-22T17:59:55Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2026-12-22T17:59:55Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 490 ms | 2026-12-22T18:01:44Z |  |
| 5 minut tishiny | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:21Z | connection error: ConnectError: All connection attempts failed |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 470 ms | 2026-12-22T17:59:12Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 829 ms | 2026-12-22T18:01:21Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 51 ms | 2026-12-22T17:59:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-22T18:00:57Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:58:45Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 270 ms | 2026-12-22T18:00:07Z |  |
| Abai TV | `UNKNOWN` | 4 | 200 | 692 ms | 2026-12-22T18:02:40Z | request budget exhausted |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 210 ms | 2026-12-22T17:58:45Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 305 ms | 2026-12-22T18:02:59Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-22T18:00:30Z |  |
| ACN TV | `VERIFIED_WORKING` | 5 | 200 | 247 ms | 2026-12-22T17:59:19Z |  |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 209 ms | 2026-12-22T18:01:56Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2026-12-22T18:00:15Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 587 ms | 2026-12-22T18:01:58Z |  |
| Afontovo | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:21Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 655 ms | 2026-12-22T18:04:23Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 449 ms | 2026-12-22T18:04:28Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 587 ms | 2026-12-22T18:00:45Z | 720p |
| Air Connect TV | `UNKNOWN` | 2 | 403 | 446 ms | 2026-12-22T17:59:55Z | HTTP 403 forbidden (could be regional limits or access control) |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 169 ms | 2026-12-22T17:58:45Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2026-12-22T18:03:25Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 171 ms | 2026-12-22T18:03:37Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 246 ms | 2026-12-22T18:02:59Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 571 ms | 2026-12-22T18:02:45Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2026-12-22T18:02:44Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2026-12-22T18:02:45Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2026-12-22T18:01:09Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 329 ms | 2026-12-22T18:00:08Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-22T18:00:15Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2026-12-22T17:58:47Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 814 ms | 2026-12-22T17:59:43Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:03:13Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 696 ms | 2026-12-22T17:58:47Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:02:38Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:03Z | connection error: ConnectError: All connection attempts failed |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 926 ms | 2026-12-22T18:01:58Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 438 ms | 2026-12-22T17:59:56Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 557 ms | 2026-12-22T18:01:21Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 579 ms | 2026-12-22T18:03:13Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 863 ms | 2026-12-22T18:03:37Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2026-12-22T18:03:53Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2026-12-22T18:04:01Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 638 ms | 2026-12-22T18:04:07Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 563 ms | 2026-12-22T18:04:14Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 675 ms | 2026-12-22T18:04:20Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 526 ms | 2026-12-22T18:04:25Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 629 ms | 2026-12-22T18:04:34Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 643 ms | 2026-12-22T18:04:39Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 580 ms | 2026-12-22T18:04:45Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 556 ms | 2026-12-22T18:04:50Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 624 ms | 2026-12-22T18:04:56Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2026-12-22T18:05:01Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 4539 ms | 2026-12-22T18:05:10Z |  |
| ANTENNA German Cinema | `UNAVAILABLE` | 2 | 502 | 7208 ms | 2026-12-22T18:05:25Z | HTTP 502 (server error) |
| ANTENNA History Movies | `UNAVAILABLE` | 2 | 502 | 6947 ms | 2026-12-22T18:05:41Z | HTTP 502 (server error) |
| ANTENNA Hollywood Classics | `UNAVAILABLE` | 2 | 502 | 7118 ms | 2026-12-22T18:05:58Z | HTTP 502 (server error) |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 2950 ms | 2026-12-22T18:06:31Z |  |
| ANTENNA Horror | `UNAVAILABLE` | 2 | 502 | 7123 ms | 2026-12-22T18:06:14Z | HTTP 502 (server error) |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 1720 ms | 2026-12-22T18:06:42Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 948 ms | 2026-12-22T18:07:10Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 1106 ms | 2026-12-22T18:07:23Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 4955 ms | 2026-12-22T18:07:31Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 1329 ms | 2026-12-22T18:07:46Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 815 ms | 2026-12-22T18:07:58Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 1265 ms | 2026-12-22T18:08:09Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 674 ms | 2026-12-22T18:08:25Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 935 ms | 2026-12-22T18:08:32Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:27Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:02:31Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2026-12-22T17:59:32Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 607 ms | 2026-12-22T18:00:28Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 828 ms | 2026-12-22T18:02:39Z | 1080p |
| ARTE (Deutsch) | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:27Z | connection error: ConnectError: All connection attempts failed |
| ARTE (Français) | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:21Z | connection error: ConnectError: All connection attempts failed |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2026-12-22T18:01:33Z | no response within 10s |
| Asharq News | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:32Z | connection error: ConnectError: All connection attempts failed |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:00:40Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2026-12-22T18:01:22Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 679 ms | 2026-12-22T18:03:13Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-22T18:01:52Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2026-12-22T17:59:44Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 190 ms | 2026-12-22T18:02:03Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 1064 ms | 2026-12-22T18:01:05Z | 480p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 589 ms | 2026-12-22T18:02:46Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 611 ms | 2026-12-22T18:03:22Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2026-12-22T18:00:03Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2026-12-22T18:03:05Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 42 ms | 2026-12-22T17:59:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2026-12-22T18:00:19Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2026-12-22T18:00:20Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2026-12-22T18:02:04Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2026-12-22T17:59:08Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 566 ms | 2026-12-22T17:59:20Z |  |
| Bailen TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:59:44Z | connection error: ConnectError: All connection attempts failed |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-22T17:58:52Z | 1080p |
| Balabol | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:13Z | connection error: ConnectError: All connection attempts failed |
| Balapan | `UNKNOWN` | 4 | 200 | 695 ms | 2026-12-22T18:02:41Z | request budget exhausted |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2026-12-22T17:58:54Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2026-12-22T18:01:11Z |  |
| BATV Government TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:20Z | connection error: ConnectError: All connection attempts failed |
| BATV | `UNAVAILABLE` | 2 | 503 | 5097 ms | 2026-12-22T18:02:05Z | HTTP 503 (server error) |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 652 ms | 2026-12-22T18:01:57Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2026-12-22T18:00:57Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 636 ms | 2026-12-22T17:58:57Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 613 ms | 2026-12-22T18:01:06Z | 450p |
| BIG Civic Channel | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-22T18:02:05Z | 1080p |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 669 ms | 2026-12-22T18:02:15Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 657 ms | 2026-12-22T18:03:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:00:06Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Kids | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:03:05Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Lifestyle | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:03:26Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-22T18:01:52Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 94 ms | 2026-12-22T18:02:05Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 94 ms | 2026-12-22T18:02:56Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1205 ms | 2026-12-22T18:02:17Z |  |
| Bonce TV | `VERIFIED_WORKING` | 5 | 200 | 173 ms | 2026-12-22T17:59:28Z | 480p |
| Botflix News Network | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:07Z | connection error: ConnectError: All connection attempts failed |
| Botflix Radioo | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:14Z | connection error: ConnectError: All connection attempts failed |
| Botflix TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:32Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:02Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen Süd | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:25Z | connection error: ConnectError: All connection attempts failed |
| BTB Info | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:06Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| BTB | `INVALID_STREAM` | 3 | 200 | 609 ms | 2026-12-22T18:01:06Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2026-12-22T17:59:27Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2026-12-22T17:59:13Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 885 ms | 2026-12-22T17:59:44Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-22T18:00:45Z | 720p |
| BX Arts | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:22Z | connection error: ConnectError: All connection attempts failed |
| BX Culture | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:57Z | connection error: ConnectError: All connection attempts failed |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 2341 ms | 2026-12-22T18:02:16Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 173 ms | 2026-12-22T18:00:56Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 31 ms | 2026-12-22T18:03:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 623 ms | 2026-12-22T17:58:48Z |  |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 243 ms | 2026-12-22T18:01:09Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 206 ms | 2026-12-22T18:00:01Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 528 ms | 2026-12-22T17:59:45Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:00:57Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-22T17:59:38Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2026-12-22T17:59:27Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 997 ms | 2026-12-22T17:59:04Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2026-12-22T18:02:16Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2026-12-22T18:00:53Z | no response within 10s |
| Canal Once | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:43Z | connection error: ConnectError: All connection attempts failed |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 539 ms | 2026-12-22T17:59:47Z | 360p |
| Canal Pulpo TV | `VERIFIED_WORKING` | 5 | 200 | 209 ms | 2026-12-22T17:58:49Z |  |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 585 ms | 2026-12-22T17:59:04Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:00:25Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2026-12-22T18:02:43Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 92 ms | 2026-12-22T18:02:07Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 31 ms | 2026-12-22T18:02:59Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 201 ms | 2026-12-22T18:02:07Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `UNAVAILABLE` | 4 | 200 | 154 ms | 2026-12-22T17:59:21Z | segment: HTTP 404 (stream not found) |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 85 ms | 2026-12-22T18:03:01Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2026-12-22T18:01:59Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 729 ms | 2026-12-22T18:03:01Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2026-12-22T17:59:21Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2026-12-22T17:59:22Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 785 ms | 2026-12-22T17:59:22Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 479 ms | 2026-12-22T17:59:23Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2026-12-22T17:59:23Z |  |
| Chamber TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:42Z | connection error: ConnectError: All connection attempts failed |
| Channel 7 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:34Z | connection error: ConnectError: All connection attempts failed |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 967 ms | 2026-12-22T18:00:16Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 673 ms | 2026-12-22T18:00:08Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2026-12-22T18:02:59Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-22T18:01:35Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2026-12-22T17:59:23Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 556 ms | 2026-12-22T18:01:44Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:03:06Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 201 ms | 2026-12-22T17:59:02Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 466 ms | 2026-12-22T17:59:05Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `INVALID_STREAM` | 3 | 200 | 128 ms | 2026-12-22T18:02:07Z | manifest: body does not start with #EXTM3U |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 1217 ms | 2026-12-22T17:58:55Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 464 ms | 2026-12-22T18:00:04Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 81 ms | 2026-12-22T17:59:08Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2026-12-22T18:03:00Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 275 ms | 2026-12-22T18:03:24Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2026-12-22T18:03:37Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2026-12-22T18:03:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 633 ms | 2026-12-22T17:59:48Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 33 ms | 2026-12-22T18:02:59Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 60 ms | 2026-12-22T18:02:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2026-12-22T18:02:58Z | 1080p |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 535 ms | 2026-12-22T18:03:03Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 199 ms | 2026-12-22T18:03:26Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 678 ms | 2026-12-22T18:03:38Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 540 ms | 2026-12-22T18:03:47Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 524 ms | 2026-12-22T18:03:54Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 569 ms | 2026-12-22T18:00:50Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | 503 | 10 ms | 2026-12-22T18:02:24Z | HTTP 503 (server error) |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 151 ms | 2026-12-22T18:02:08Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2026-12-22T18:03:17Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 150 ms | 2026-12-22T18:03:33Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:58:52Z | connection error: ConnectError: All connection attempts failed |
| CTB Perth Movies Channel | `TIMEOUT` | 2 | – | – | 2026-12-22T17:58:52Z | no response within 10s |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2026-12-22T17:59:02Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 561 ms | 2026-12-22T17:59:00Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 952 ms | 2026-12-22T18:01:33Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 586 ms | 2026-12-22T18:01:22Z |  |
| Das Erste | `VERIFIED_WORKING` | 5 | 200 | 617 ms | 2026-12-22T18:02:25Z | 1080p |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-22T17:59:32Z | 1080p |
| DBS TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:40Z | connection error: ConnectError: All connection attempts failed |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 373 ms | 2026-12-22T18:02:08Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2026-12-22T18:03:16Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 791 ms | 2026-12-22T18:00:06Z |  |
| Detroit Channel 10 | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2026-12-22T18:02:08Z | 720p |
| Detroit Channel 21 | `VERIFIED_WORKING` | 5 | 200 | 181 ms | 2026-12-22T18:03:17Z | 720p |
| Detroit Channel 22 | `VERIFIED_WORKING` | 5 | 200 | 136 ms | 2026-12-22T18:03:32Z | 720p |
| Detroit Channel 68 | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2026-12-22T18:03:41Z | 720p |
| Digital Channel | `TIMEOUT` | 2 | – | – | 2026-12-22T17:59:01Z | no response within 10s |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 128 ms | 2026-12-22T18:03:32Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2026-12-22T18:03:41Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 650 ms | 2026-12-22T18:01:36Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 645 ms | 2026-12-22T18:03:14Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-22T18:03:34Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-22T18:03:46Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 650 ms | 2026-12-22T18:03:54Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-22T18:04:01Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 649 ms | 2026-12-22T18:04:08Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 651 ms | 2026-12-22T18:04:16Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-22T18:04:23Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 645 ms | 2026-12-22T18:04:30Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2026-12-22T18:04:37Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2026-12-22T18:04:44Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-22T18:04:52Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 648 ms | 2026-12-22T18:04:58Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-22T18:05:06Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 824 ms | 2026-12-22T17:59:23Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 610 ms | 2026-12-22T18:01:12Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 166 ms | 2026-12-22T17:59:11Z | 1080p |
| DR1 | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2026-12-22T18:02:30Z | 1080p |
| DT Play | `VERIFIED_WORKING` | 5 | 200 | 981 ms | 2026-12-22T17:59:03Z |  |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 771 ms | 2026-12-22T18:01:04Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 775 ms | 2026-12-22T18:02:01Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 532 ms | 2026-12-22T18:00:52Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-22T18:02:24Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 183 ms | 2026-12-22T18:02:24Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2026-12-22T18:02:24Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 597 ms | 2026-12-22T18:00:29Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 605 ms | 2026-12-22T18:03:07Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 583 ms | 2026-12-22T18:00:31Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2026-12-22T18:03:08Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 514 ms | 2026-12-22T18:03:58Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 596 ms | 2026-12-22T18:03:31Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 582 ms | 2026-12-22T18:03:51Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-22T18:03:41Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 604 ms | 2026-12-22T18:01:03Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-22T18:01:44Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2026-12-22T18:01:45Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 34 ms | 2026-12-22T18:03:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-22T17:59:38Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 610 ms | 2026-12-22T17:59:49Z | 1080p |
| eldo.TV | `VERIFIED_WORKING` | 5 | 200 | 203 ms | 2026-12-22T18:00:41Z |  |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 725 ms | 2026-12-22T17:59:29Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 697 ms | 2026-12-22T18:02:19Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2026-12-22T18:01:40Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 638 ms | 2026-12-22T18:01:12Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 36 ms | 2026-12-22T18:03:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2026-12-22T18:02:31Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 175 ms | 2026-12-22T18:03:21Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 778 ms | 2026-12-22T18:03:02Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 781 ms | 2026-12-22T17:59:41Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 783 ms | 2026-12-22T18:03:29Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 173 ms | 2026-12-22T18:03:28Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-22T18:03:39Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2026-12-22T18:03:49Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2026-12-22T18:04:12Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2026-12-22T18:04:17Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2026-12-22T18:04:01Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2026-12-22T18:03:04Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2026-12-22T18:04:06Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2026-12-22T17:59:56Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2026-12-22T18:03:56Z | 720p |
| Farra Play | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2026-12-22T18:01:10Z |  |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 375 ms | 2026-12-22T17:58:47Z | 720p |
| Finest TV | `VERIFIED_WORKING` | 5 | 200 | 587 ms | 2026-12-22T17:59:33Z |  |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 166 ms | 2026-12-22T18:02:08Z | 1080p |
| FNX | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:58Z | connection error: ConnectError: All connection attempts failed |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 548 ms | 2026-12-22T18:03:10Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-22T18:02:30Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:03Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2026-12-22T18:00:54Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2026-12-22T18:02:08Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2026-12-22T18:02:09Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 730 ms | 2026-12-22T18:03:44Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2026-12-22T18:02:31Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2026-12-22T18:03:37Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 493 ms | 2026-12-22T18:03:21Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 611 ms | 2026-12-22T18:01:03Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 526 ms | 2026-12-22T17:58:51Z |  |
| Fun Vision | `UNAVAILABLE` | 3 | 200 | 836 ms | 2026-12-22T18:02:17Z | variant playlist: HTTP 404 (stream not found) |
| FX 1 | `TIMEOUT` | 2 | – | – | 2026-12-22T18:00:22Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 455 ms | 2026-12-22T18:00:22Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 197 ms | 2026-12-22T18:00:55Z | 720p |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2026-12-22T18:02:30Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2026-12-22T18:02:09Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2026-12-22T18:03:21Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2026-12-22T18:03:47Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:53Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-22T17:59:49Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2026-12-22T18:01:23Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 1865 ms | 2026-12-22T18:01:24Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 437 ms | 2026-12-22T18:01:45Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 1766 ms | 2026-12-22T17:59:24Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 791 ms | 2026-12-22T18:00:08Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 1681 ms | 2026-12-22T17:59:25Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-22T18:02:54Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 1180 ms | 2026-12-22T17:59:11Z | 720p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-22T17:59:25Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| Harbin Movie Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:03:01Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T17:59:01Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `VERIFIED_WORKING` | 5 | 200 | 112 ms | 2026-12-22T18:02:58Z | 1080p |
| HKTV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:09Z | connection error: ConnectError: All connection attempts failed |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1323 ms | 2026-12-22T18:00:32Z | 352p |
| HLAN-DTV | `UNKNOWN` | 2 | 403 | 756 ms | 2026-12-22T18:00:32Z | HTTP 403 forbidden (could be regional limits or access control) |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 824 ms | 2026-12-22T18:00:32Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2026-12-22T18:00:33Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 650 ms | 2026-12-22T18:00:33Z | 720p |
| HLDG-DTV | `UNKNOWN` | 2 | 403 | 429 ms | 2026-12-22T18:00:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 809 ms | 2026-12-22T18:00:33Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 620 ms | 2026-12-22T18:00:34Z | 720p |
| HLKJ-DTV | `UNAVAILABLE` | 3 | 200 | 699 ms | 2026-12-22T18:00:36Z | variant playlist: HTTP 404 (stream not found) |
| HOY TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:33Z | connection error: ConnectError: All connection attempts failed |
| Huacho Peru TV | `UNAVAILABLE` | 2 | 530 | 80 ms | 2026-12-22T18:01:03Z | HTTP 530 (server error) |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-22T17:59:49Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 1080 ms | 2026-12-22T17:59:25Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 627 ms | 2026-12-22T18:01:13Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2026-12-22T17:59:28Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 575 ms | 2026-12-22T18:01:55Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1092 ms | 2026-12-22T18:00:09Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 150 ms | 2026-12-22T18:00:01Z |  |
| ICONE TV | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2026-12-22T17:59:01Z |  |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2026-12-22T17:58:53Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2026-12-22T18:02:01Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 466 ms | 2026-12-22T18:01:47Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2026-12-22T18:00:01Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 446 ms | 2026-12-22T18:01:13Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 438 ms | 2026-12-22T18:03:12Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 1134 ms | 2026-12-22T18:02:36Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2026-12-22T18:00:11Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 632 ms | 2026-12-22T17:59:49Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 791 ms | 2026-12-22T18:01:13Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 886 ms | 2026-12-22T17:59:59Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-22T18:02:02Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:03:26Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 780 ms | 2026-12-22T18:01:55Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 946 ms | 2026-12-22T18:01:24Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:03:37Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:03:42Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 680 ms | 2026-12-22T17:58:49Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 563 ms | 2026-12-22T18:03:30Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 736 ms | 2026-12-22T17:59:30Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 735 ms | 2026-12-22T17:59:25Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 651 ms | 2026-12-22T18:00:58Z |  |
| Jingmen Comprehensive News Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:59:26Z | connection error: ConnectError: All connection attempts failed |
| Jogja TV | `UNAVAILABLE` | 2 | 404 | 827 ms | 2026-12-22T18:00:06Z | HTTP 404 (stream not found) |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 523 ms | 2026-12-22T18:00:25Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 470 ms | 2026-12-22T17:59:27Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2026-12-22T18:00:27Z |  |
| Kan 11 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:34Z | connection error: ConnectError: All connection attempts failed |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:58:56Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 560 ms | 2026-12-22T18:02:54Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 514 ms | 2026-12-22T18:00:51Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 498 ms | 2026-12-22T18:01:14Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-22T18:01:57Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 682 ms | 2026-12-22T18:02:37Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T17:59:19Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:27Z | connection error: ConnectError: All connection attempts failed |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 238 ms | 2026-12-22T17:59:05Z |  |
| Kriti TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:32Z | connection error: ConnectError: All connection attempts failed |
| KTK | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:37Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 703 ms | 2026-12-22T18:00:36Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 665 ms | 2026-12-22T18:01:58Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 277 ms | 2026-12-22T18:01:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 578 ms | 2026-12-22T18:02:31Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 27 ms | 2026-12-22T18:03:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 29 ms | 2026-12-22T18:03:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 31 ms | 2026-12-22T18:03:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 34 ms | 2026-12-22T18:03:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 29 ms | 2026-12-22T17:59:49Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-22T18:03:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 32 ms | 2026-12-22T18:02:31Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2026-12-22T18:01:04Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 28 ms | 2026-12-22T18:03:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| Laboral TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T17:59:06Z | DNS resolution failed for tv.laboralsst.com.br: [Errno -2] Name or service not known |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 151 ms | 2026-12-22T18:02:10Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 640 ms | 2026-12-22T18:02:16Z | 1080p |
| Larivision TV | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2026-12-22T17:59:39Z |  |
| Laura Dave Media TV | `VERIFIED_WORKING` | 5 | 200 | 464 ms | 2026-12-22T17:59:20Z | 720p |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 90 ms | 2026-12-22T18:02:10Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `UNAVAILABLE` | 3 | 200 | 143 ms | 2026-12-22T17:59:56Z | connection error: ConnectError |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:34Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2026-12-22T18:00:01Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2026-12-22T17:59:13Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 155 ms | 2026-12-22T18:02:10Z | HTTP 404 (stream not found) |
| LIVExLIVE | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2026-12-22T18:02:10Z | 1080p |
| Love TV | `UNAVAILABLE` | 2 | 404 | 565 ms | 2026-12-22T18:03:38Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 181 ms | 2026-12-22T18:00:40Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2026-12-22T18:03:09Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2026-12-22T18:03:30Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 29 ms | 2026-12-22T18:03:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 460 ms | 2026-12-22T18:03:46Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:00:41Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 655 ms | 2026-12-22T18:02:42Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2026-12-22T17:59:39Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 545 ms | 2026-12-22T18:00:43Z | 720p |
| M-Net HD | `INVALID_STREAM` | 3 | 200 | 532 ms | 2026-12-22T18:00:51Z | unexpected content type text/html |
| M-Net Info | `INVALID_STREAM` | 3 | 200 | 527 ms | 2026-12-22T18:03:10Z | unexpected content type text/html |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 390 ms | 2026-12-22T18:00:52Z | unexpected content type text/html |
| M-Net Sport | `INVALID_STREAM` | 3 | 200 | 546 ms | 2026-12-22T18:03:30Z | unexpected content type text/html |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 437 ms | 2026-12-22T18:00:54Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 39 ms | 2026-12-22T17:59:49Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 49 ms | 2026-12-22T17:59:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 461 ms | 2026-12-22T17:58:55Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 200 ms | 2026-12-22T18:02:16Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 264 ms | 2026-12-22T17:59:06Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2026-12-22T18:01:37Z |  |
| MDR Sachsen | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:29Z | connection error: ConnectError: All connection attempts failed |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 485 ms | 2026-12-22T18:02:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:29Z | connection error: ConnectError: All connection attempts failed |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 204 ms | 2026-12-22T17:58:49Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 446 ms | 2026-12-22T18:00:22Z |  |
| Metaleitor TV | `UNKNOWN` | 2 | 403 | 263 ms | 2026-12-22T18:02:59Z | HTTP 403 forbidden (could be regional limits or access control) |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 693 ms | 2026-12-22T17:59:12Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2026-12-22T18:01:04Z |  |
| Mir Belogorya | `TIMEOUT` | 4 | 200 | 642 ms | 2026-12-22T18:01:24Z | timed out after manifest was fetched |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2026-12-22T18:00:53Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2026-12-22T18:03:11Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 487 ms | 2026-12-22T18:03:32Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2026-12-22T18:03:42Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2026-12-22T18:01:47Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2026-12-22T18:00:45Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 551 ms | 2026-12-22T18:03:10Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2026-12-22T18:00:46Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 577 ms | 2026-12-22T17:59:27Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 441 ms | 2026-12-22T18:00:44Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2026-12-22T18:00:05Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 763 ms | 2026-12-22T18:01:43Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 623 ms | 2026-12-22T18:00:30Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 448 ms | 2026-12-22T18:02:11Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2026-12-22T18:00:00Z | 1080p |
| Nanduti | `UNKNOWN` | 2 | 403 | 94 ms | 2026-12-22T18:01:10Z | HTTP 403 forbidden (could be regional limits or access control) |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 494 ms | 2026-12-22T18:01:24Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 781 ms | 2026-12-22T17:59:54Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 563 ms | 2026-12-22T18:03:44Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 599 ms | 2026-12-22T18:01:14Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2026-12-22T18:02:11Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2026-12-22T18:03:19Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-22T18:03:35Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 689 ms | 2026-12-22T18:02:11Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2026-12-22T17:59:54Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2026-12-22T17:59:33Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:02Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Niedersachsen | `VERIFIED_WORKING` | 5 | 200 | 485 ms | 2026-12-22T18:03:26Z | 1080p |
| NDR Fernsehen Schleswig-Holstein | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2026-12-22T18:03:40Z | 1080p |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 248 ms | 2026-12-22T18:02:35Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 257 ms | 2026-12-22T18:02:36Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 545 ms | 2026-12-22T18:03:01Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2026-12-22T17:59:27Z |  |
| Nevskiy | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:31Z | connection error: ConnectError: All connection attempts failed |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2026-12-22T17:58:47Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 730 ms | 2026-12-22T18:00:56Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 184 ms | 2026-12-22T18:02:39Z | 720p |
| NickOnline | `INVALID_STREAM` | 3 | 218 | 366 ms | 2026-12-22T17:59:06Z | manifest: body does not start with #EXTM3U |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 961 ms | 2026-12-22T17:59:55Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-22T18:02:30Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2026-12-22T17:59:04Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 574 ms | 2026-12-22T18:01:18Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 30 ms | 2026-12-22T18:02:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 925 ms | 2026-12-22T17:59:35Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 173 ms | 2026-12-22T18:03:20Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2026-12-22T18:03:36Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 59 ms | 2026-12-22T18:03:42Z |  |
| NTD TV | `VERIFIED_WORKING` | 5 | 200 | 202 ms | 2026-12-22T18:02:11Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 40 ms | 2026-12-22T18:01:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 197 ms | 2026-12-22T18:03:30Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 172 ms | 2026-12-22T18:03:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 170 ms | 2026-12-22T18:03:38Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 593 ms | 2026-12-22T17:59:49Z | 1080p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2026-12-22T17:59:50Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 907 ms | 2026-12-22T17:59:37Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 648 ms | 2026-12-22T17:59:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 599 ms | 2026-12-22T18:03:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 566 ms | 2026-12-22T18:00:11Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 248 ms | 2026-12-22T18:01:04Z | 1080p |
| ONE | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:30Z | connection error: ConnectError: All connection attempts failed |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 199 ms | 2026-12-22T18:03:44Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-22T18:01:55Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 943 ms | 2026-12-22T17:58:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 739 ms | 2026-12-22T17:58:45Z | 720p |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 672 ms | 2026-12-22T17:58:45Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 560 ms | 2026-12-22T17:59:13Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 936 ms | 2026-12-22T18:00:36Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 436 ms | 2026-12-22T18:00:23Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 900 ms | 2026-12-22T18:00:39Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 853 ms | 2026-12-22T17:59:58Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2026-12-22T18:02:11Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2026-12-22T17:59:11Z |  |
| Paraguay TV | `TIMEOUT` | 2 | – | – | 2026-12-22T18:01:10Z | no response within 10s |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 579 ms | 2026-12-22T18:03:01Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 545 ms | 2026-12-22T18:00:07Z |  |
| PBS Kids Alaska | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:40Z | connection error: ConnectError: All connection attempts failed |
| PBS Kids Hawaii | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:47Z | connection error: ConnectError: All connection attempts failed |
| PBS Kids Mountain | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:19Z | connection error: ConnectError: All connection attempts failed |
| PBS Kids Pacific | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:33Z | connection error: ConnectError: All connection attempts failed |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 128 ms | 2026-12-22T18:02:13Z | 720p |
| PBS | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:11Z | connection error: ConnectError: All connection attempts failed |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2026-12-22T18:00:25Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-22T18:03:07Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2026-12-22T18:03:30Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2026-12-22T18:01:55Z | no response within 10s |
| Perviy otdel | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:39Z | connection error: ConnectError: All connection attempts failed |
| Pes | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:46Z | connection error: ConnectError: All connection attempts failed |
| phoenix | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:27Z | connection error: ConnectError: All connection attempts failed |
| Pleasant Programming | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:40Z | connection error: ConnectError: All connection attempts failed |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 266 ms | 2026-12-22T17:58:45Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 939 ms | 2026-12-22T17:59:31Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 1192 ms | 2026-12-22T18:01:49Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 1192 ms | 2026-12-22T18:03:14Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 1181 ms | 2026-12-22T18:03:34Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 1187 ms | 2026-12-22T18:03:47Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 1236 ms | 2026-12-22T18:03:54Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 1191 ms | 2026-12-22T18:04:02Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 1186 ms | 2026-12-22T18:04:10Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2026-12-22T18:00:27Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-22T18:00:12Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 538 ms | 2026-12-22T18:00:46Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:47Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2026-12-22T18:02:45Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 492 ms | 2026-12-22T18:03:22Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 546 ms | 2026-12-22T18:03:37Z |  |
| Qmusic | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:58Z | connection error: ConnectError: All connection attempts failed |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2026-12-22T18:00:38Z | no response within 10s |
| QPVN | `VERIFIED_WORKING` | 5 | 200 | 708 ms | 2026-12-22T18:02:16Z | 1080p |
| QTV Gambia | `TIMEOUT` | 2 | – | – | 2026-12-22T17:59:59Z | no response within 10s |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2026-12-22T18:01:34Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-22T18:03:42Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 576 ms | 2026-12-22T18:00:58Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2026-12-22T18:00:02Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 230 ms | 2026-12-22T18:00:25Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 711 ms | 2026-12-22T17:59:14Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 654 ms | 2026-12-22T18:00:59Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 581 ms | 2026-12-22T18:01:06Z | 1080p |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 297 ms | 2026-12-22T18:03:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 336 ms | 2026-12-22T18:03:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 278 ms | 2026-12-22T18:00:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 277 ms | 2026-12-22T18:00:25Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 329 ms | 2026-12-22T18:03:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 426 ms | 2026-12-22T18:03:06Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 389 ms | 2026-12-22T18:03:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:38Z | connection error: ConnectError: All connection attempts failed |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 253 ms | 2026-12-22T18:03:53Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 432 ms | 2026-12-22T18:03:55Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 409 ms | 2026-12-22T18:03:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 797 ms | 2026-12-22T18:03:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 302 ms | 2026-12-22T18:03:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2026-12-22T18:00:06Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 682 ms | 2026-12-22T18:02:13Z | 1080p |
| rbb Fernsehen Berlin | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:29Z | connection error: ConnectError: All connection attempts failed |
| rbb Fernsehen Brandenburg | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:29Z | connection error: ConnectError: All connection attempts failed |
| RBK-TV | `TIMEOUT` | 4 | 200 | 757 ms | 2026-12-22T18:01:25Z | timed out after manifest was fetched |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 153 ms | 2026-12-22T18:02:13Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2026-12-22T18:01:14Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 38 ms | 2026-12-22T17:58:45Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 937 ms | 2026-12-22T18:02:28Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 909 ms | 2026-12-22T17:59:59Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 30 ms | 2026-12-22T18:03:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 563 ms | 2026-12-22T18:03:53Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2026-12-22T18:02:33Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 258 ms | 2026-12-22T18:02:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:43Z | connection error: ConnectError: All connection attempts failed |
| RTL Tele Letzebuerg | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:43Z | connection error: ConnectError: All connection attempts failed |
| RTL Web Radio TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:44Z | connection error: ConnectError: All connection attempts failed |
| RTL Zwee | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:08Z | connection error: ConnectError: All connection attempts failed |
| RTM+ | `TIMEOUT` | 2 | – | – | 2026-12-22T17:59:32Z | no response within 10s |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2026-12-22T17:58:57Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2026-12-22T17:58:57Z | 480p |
| RTRS plus | `VERIFIED_WORKING` | 5 | 200 | 896 ms | 2026-12-22T17:58:53Z | 720p |
| RTRS TV | `UNAVAILABLE` | 2 | 404 | 507 ms | 2026-12-22T17:58:53Z | HTTP 404 (stream not found) |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 167 ms | 2026-12-22T18:00:59Z | 1080p |
| RTV Noord | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2026-12-22T18:02:44Z | 1080p |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 524 ms | 2026-12-22T18:01:18Z |  |
| RTV Utrecht | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:44Z | connection error: ConnectError: All connection attempts failed |
| RTV Zenica | `UNAVAILABLE` | 2 | 404 | 511 ms | 2026-12-22T17:58:54Z | HTTP 404 (stream not found) |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 609 ms | 2026-12-22T18:01:25Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2026-12-22T18:00:16Z | 1080p |
| S4C | `UNAVAILABLE` | 3 | 200 | 1169 ms | 2026-12-22T18:02:56Z | variant playlist: HTTP 404 (stream not found) |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 812 ms | 2026-12-22T18:00:06Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 657 ms | 2026-12-22T18:01:26Z | 1080p |
| Samarra TV | `INVALID_STREAM` | 3 | 200 | 695 ms | 2026-12-22T18:00:18Z | unexpected content type text/html |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 1071 ms | 2026-12-22T18:02:34Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 1093 ms | 2026-12-22T18:03:22Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 407 ms | 2026-12-22T17:59:11Z |  |
| Señal Colombia | `VERIFIED_WORKING` | 5 | 200 | 99 ms | 2026-12-22T18:02:24Z |  |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2026-12-22T18:02:38Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 772 ms | 2026-12-22T18:01:15Z |  |
| ServusTV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:58:45Z | connection error: ConnectError: All connection attempts failed |
| SGTV | `UNAVAILABLE` | 2 | 404 | 314 ms | 2026-12-22T18:02:13Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:58:45Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2026-12-22T18:00:18Z | 1080p |
| Shandong TV Life Channel | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2026-12-22T17:59:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shandong TV Qilu Channel | `GEO_RESTRICTED` | 2 | 403 | 22 ms | 2026-12-22T18:03:01Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 579 ms | 2026-12-22T18:01:27Z | 1080p |
| Shef | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:51Z | connection error: ConnectError: All connection attempts failed |
| Sheffield Live TV | `UNAVAILABLE` | 2 | 404 | 543 ms | 2026-12-22T18:02:03Z | HTTP 404 (stream not found) |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 644 ms | 2026-12-22T18:00:02Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 263 ms | 2026-12-22T17:58:53Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 875 ms | 2026-12-22T17:59:29Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 1039 ms | 2026-12-22T18:01:55Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2026-12-22T18:03:01Z |  |
| Skoraya pomoshch | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:54Z | connection error: ConnectError: All connection attempts failed |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2026-12-22T17:58:45Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 266 ms | 2026-12-22T17:58:45Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2026-12-22T18:01:52Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 915 ms | 2026-12-22T18:00:24Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 435 ms | 2026-12-22T17:59:15Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2026-12-22T17:59:59Z |  |
| Sonovision | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2026-12-22T17:59:39Z | 614p |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2026-12-22T18:03:50Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:50Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:58Z | connection error: ConnectError: All connection attempts failed |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2026-12-22T18:02:32Z |  |
| Stingray Classica | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:59:12Z | connection error: ConnectError: All connection attempts failed |
| Stingray DJAZZ | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:00Z | connection error: ConnectError: All connection attempts failed |
| Stingray Everything '80s | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:24Z | connection error: ConnectError: All connection attempts failed |
| Stingray Hit List | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:37Z | connection error: ConnectError: All connection attempts failed |
| Stingray Holidayscapes | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:42Z | connection error: ConnectError: All connection attempts failed |
| Stingray Karaoke | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:48Z | connection error: ConnectError: All connection attempts failed |
| Stingray Naturescape | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:53Z | connection error: ConnectError: All connection attempts failed |
| Stingray Nothin' But 90s | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:54Z | connection error: ConnectError: All connection attempts failed |
| Stingray Smooth Jazz | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:57Z | connection error: ConnectError: All connection attempts failed |
| Stingray Soul Storm | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:58Z | connection error: ConnectError: All connection attempts failed |
| Stingray The Spa | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:04:00Z | connection error: ConnectError: All connection attempts failed |
| Stingray Today's K-Pop | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:04:02Z | connection error: ConnectError: All connection attempts failed |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1123 ms | 2026-12-22T18:01:37Z | 1080p |
| Streekstad Central | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:59Z | connection error: ConnectError: All connection attempts failed |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 588 ms | 2026-12-22T18:03:26Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 726 ms | 2026-12-22T18:03:00Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 30 ms | 2026-12-22T18:02:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 34 ms | 2026-12-22T18:03:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 42 ms | 2026-12-22T18:03:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:58:52Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV Australian | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:59Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV European | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:23Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Baden-Württemberg | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:30Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Rheinland-Pfalz | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:30Z | connection error: ConnectError: All connection attempts failed |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 37 ms | 2026-12-22T18:03:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 888 ms | 2026-12-22T17:58:49Z |  |
| tagesschau24 | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:25Z | connection error: ConnectError: All connection attempts failed |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 340 ms | 2026-12-22T18:00:40Z | 480p |
| TAM TV | `UNAVAILABLE` | 2 | 530 | 153 ms | 2026-12-22T18:02:16Z | HTTP 530 (server error) |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 562 ms | 2026-12-22T18:03:05Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-22T18:03:28Z | 720p |
| TBCN | `INVALID_STREAM` | 3 | 200 | 128 ms | 2026-12-22T18:02:14Z | manifest: body does not start with #EXTM3U |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2026-12-22T18:00:37Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2026-12-22T18:01:18Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2026-12-22T18:03:11Z | no response within 10s |
| TDM Information | `TIMEOUT` | 2 | – | – | 2026-12-22T18:03:39Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2026-12-22T18:04:44Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2026-12-22T18:04:00Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2026-12-22T18:04:22Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-22T17:59:50Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2026-12-22T18:01:15Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2026-12-22T18:01:16Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2026-12-22T18:00:02Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 27 ms | 2026-12-22T18:03:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:59:57Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 1203 ms | 2026-12-22T18:01:55Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:04Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 27 ms | 2026-12-22T18:02:31Z | HTTP 400 |
| TeleMia Extra | `UNAVAILABLE` | 2 | 404 | 674 ms | 2026-12-22T18:03:07Z | HTTP 404 (stream not found) |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 690 ms | 2026-12-22T18:00:26Z |  |
| Telemotril | `VERIFIED_WORKING` | 5 | 200 | 606 ms | 2026-12-22T17:59:51Z | 1080p |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 982 ms | 2026-12-22T18:00:26Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2026-12-22T18:02:14Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2026-12-22T17:58:54Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 971 ms | 2026-12-22T18:01:08Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2026-12-22T18:01:17Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 779 ms | 2026-12-22T18:00:48Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:00:27Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 563 ms | 2026-12-22T18:01:50Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 910 ms | 2026-12-22T18:02:16Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 738 ms | 2026-12-22T18:01:37Z | 1080p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-22T18:03:24Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 847 ms | 2026-12-22T18:00:12Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 668 ms | 2026-12-22T18:00:06Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 572 ms | 2026-12-22T17:59:53Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 443 ms | 2026-12-22T18:03:18Z | HTTP 401 (authentication required) |
| TJK TV | `VERIFIED_WORKING` | 5 | 200 | 934 ms | 2026-12-22T18:01:50Z | 1080p |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 245 ms | 2026-12-22T17:59:59Z |  |
| Today Radio | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:10Z | connection error: ConnectError: All connection attempts failed |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 32 ms | 2026-12-22T18:03:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2026-12-22T18:01:39Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2026-12-22T18:00:52Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 989 ms | 2026-12-22T18:03:07Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2026-12-22T18:01:04Z | 1080p |
| TRT 1 | `UNAVAILABLE` | 4 | 200 | 212 ms | 2026-12-22T18:02:51Z | segment: HTTP 404 (stream not found) |
| TRT 2 | `UNAVAILABLE` | 4 | 200 | 285 ms | 2026-12-22T18:02:54Z | segment: HTTP 404 (stream not found) |
| TRT Arabi | `VERIFIED_WORKING` | 5 | 200 | 199 ms | 2026-12-22T18:02:53Z | 1440p |
| TRT Avaz | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:55Z | connection error: ConnectError: All connection attempts failed |
| TRT Belgesel | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-22T18:02:52Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2026-12-22T18:02:52Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 1112 ms | 2026-12-22T18:02:53Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 2085 ms | 2026-12-22T18:02:55Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `VERIFIED_WORKING` | 5 | 200 | 247 ms | 2026-12-22T18:02:55Z | 720p |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 211 ms | 2026-12-22T18:02:52Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 221 ms | 2026-12-22T18:02:55Z | 1440p |
| TRT Müzik | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:52Z | connection error: ConnectError: All connection attempts failed |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 30 ms | 2026-12-22T18:02:53Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 334 ms | 2026-12-22T18:02:56Z | 1440p |
| TRT World | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:51Z | connection error: ConnectError: All connection attempts failed |
| TSV | `UNKNOWN` | 2 | 403 | 657 ms | 2026-12-22T18:00:49Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2026-12-22T18:01:50Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2026-12-22T17:59:38Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 862 ms | 2026-12-22T18:02:17Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 53 ms | 2026-12-22T18:00:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2026-12-22T17:59:07Z | no response within 10s |
| TV Câmara | `TIMEOUT` | 2 | – | – | 2026-12-22T18:02:18Z | no response within 10s |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 591 ms | 2026-12-22T17:59:39Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 169 ms | 2026-12-22T17:59:07Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2026-12-22T18:01:51Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 559 ms | 2026-12-22T18:01:19Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 1177 ms | 2026-12-22T17:59:40Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2026-12-22T18:01:34Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 614 ms | 2026-12-22T18:00:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-22T18:01:19Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 595 ms | 2026-12-22T18:01:27Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 246 ms | 2026-12-22T18:01:00Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 868 ms | 2026-12-22T17:59:15Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 804 ms | 2026-12-22T17:58:56Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 578 ms | 2026-12-22T18:02:18Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2026-12-22T17:58:50Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 633 ms | 2026-12-22T18:01:30Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2026-12-22T18:02:38Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 68 ms | 2026-12-22T18:02:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 36 ms | 2026-12-22T17:59:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 33 ms | 2026-12-22T18:03:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 34 ms | 2026-12-22T18:03:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 34 ms | 2026-12-22T18:03:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 39 ms | 2026-12-22T18:03:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2026-12-22T18:03:48Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 672 ms | 2026-12-22T18:01:56Z | HTTP 404 (stream not found) |
| TVC Benin | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-22T17:59:02Z | 720p |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 451 ms | 2026-12-22T18:02:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 451 ms | 2026-12-22T18:03:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 450 ms | 2026-12-22T18:03:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 462 ms | 2026-12-22T18:02:43Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 484 ms | 2026-12-22T18:03:03Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 488 ms | 2026-12-22T18:03:28Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 1124 ms | 2026-12-22T18:03:52Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 479 ms | 2026-12-22T18:03:38Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 1132 ms | 2026-12-22T18:02:19Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2026-12-22T18:03:45Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2026-12-22T18:01:08Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 558 ms | 2026-12-22T18:01:09Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 617 ms | 2026-12-22T18:00:07Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2026-12-22T17:59:07Z |  |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 1004 ms | 2026-12-22T18:00:54Z |  |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2026-12-22T18:03:05Z | 720p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2026-12-22T18:02:46Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2026-12-22T18:02:46Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2026-12-22T18:02:47Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2026-12-22T18:02:49Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2026-12-22T18:02:50Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 332 ms | 2026-12-22T18:02:49Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 423 ms | 2026-12-22T18:02:49Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2026-12-22T18:02:42Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2026-12-22T18:02:50Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2026-12-22T18:02:51Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 502 ms | 2026-12-22T18:02:34Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-22T18:03:22Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 846 ms | 2026-12-22T18:01:00Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 26 ms | 2026-12-22T18:03:11Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 26 ms | 2026-12-22T18:03:30Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `UNKNOWN` | 4 | 200 | 54 ms | 2026-12-22T18:03:39Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 31 ms | 2026-12-22T18:03:45Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 448 ms | 2026-12-22T18:03:51Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 644 ms | 2026-12-22T18:03:54Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 630 ms | 2026-12-22T18:03:57Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 655 ms | 2026-12-22T18:04:00Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2026-12-22T18:01:02Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 485 ms | 2026-12-22T18:04:02Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 612 ms | 2026-12-22T18:04:06Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 414 ms | 2026-12-22T17:59:15Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 760 ms | 2026-12-22T18:00:39Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 97 ms | 2026-12-22T18:00:52Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-22T18:02:39Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:00:54Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 1238 ms | 2026-12-22T18:01:29Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2026-12-22T18:00:49Z | 1080p |
| UTV | `TIMEOUT` | 2 | – | – | 2026-12-22T17:59:41Z | no response within 10s |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 521 ms | 2026-12-22T17:59:42Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-22T18:03:02Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2026-12-22T18:03:28Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2026-12-22T18:03:40Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-22T17:59:53Z |  |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 662 ms | 2026-12-22T18:00:44Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 779 ms | 2026-12-22T18:00:25Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 779 ms | 2026-12-22T18:00:12Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:30Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2026-12-22T18:00:49Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 904 ms | 2026-12-22T18:02:33Z | 720p |
| VSCTV | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:14Z | connection error: ConnectError: All connection attempts failed |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2026-12-22T18:01:03Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 605 ms | 2026-12-22T17:59:15Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 748 ms | 2026-12-22T18:00:13Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2026-12-22T18:02:15Z | 1080p |
| WDR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:28Z | connection error: ConnectError: All connection attempts failed |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:15Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 176 ms | 2026-12-22T18:03:32Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2026-12-22T18:03:41Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 260 ms | 2026-12-22T18:03:14Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 194 ms | 2026-12-22T18:03:50Z | 720p |
| World Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:58Z | connection error: ConnectError: All connection attempts failed |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 230 ms | 2026-12-22T18:02:15Z | unexpected content type text/html |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 211 ms | 2026-12-22T17:58:47Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 79 ms | 2026-12-22T18:03:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 56 ms | 2026-12-22T18:02:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 45 ms | 2026-12-22T18:03:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2026-12-22T17:59:38Z | 720p |
| YourTime TV | `INVALID_STREAM` | 3 | 200 | 197 ms | 2026-12-22T18:00:24Z | unexpected content type text/html |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2026-12-22T18:03:55Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2026-12-22T18:03:59Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:01:56Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 485 ms | 2026-12-22T18:01:51Z | 1080p |
| ZB Cartoon | `TIMEOUT` | 2 | – | – | 2026-12-22T18:00:14Z | no response within 10s |
| ZB Cinema | `TIMEOUT` | 2 | – | – | 2026-12-22T18:03:06Z | no response within 10s |
| ZB Music | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:35Z | connection error: ConnectError: All connection attempts failed |
| ZDF | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:26Z | connection error: ConnectError: All connection attempts failed |
| ZDFinfo | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:02:26Z | connection error: ConnectError: All connection attempts failed |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 477 ms | 2026-12-22T18:02:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:04:04Z | connection error: ConnectError: All connection attempts failed |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 537 ms | 2026-12-22T18:01:03Z | HTTP 404 (stream not found) |
| ZillarBarta News | `UNAVAILABLE` | 2 | – | – | 2026-12-22T18:03:44Z | connection error: ConnectError: All connection attempts failed |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2026-12-22T18:00:53Z |  |

## Changes since the previous run

Compared with the run at 2026-12-22T10:20:09Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 15 |
| Newly quarantined | 5 |
| Restored (verified again after quarantine) | 5 |
| Removed from publication | 0 |

Published 658 · verified playlist 581 · quarantined 184 · pending authorization 5 · integrity OK. Details: `reports/changes.md`.

Tiers: official 658 (581 verified) · community 3971 verified / 555 untested · free VOD 10418 items.

**Needs attention:**

- 5 channel(s) newly quarantined (failing repeatedly)
