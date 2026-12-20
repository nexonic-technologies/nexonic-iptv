# Verification report

- Run: `run-20261220T160927Z`
- Started: 2026-12-20T16:09:27Z (UTC) · Finished: 2026-12-20T16:18:16Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 862

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 2 |
| `GEO_RESTRICTED` | 69 |
| `INVALID_STREAM` | 9 |
| `TIMEOUT` | 32 |
| `UNAVAILABLE` | 159 |
| `UNKNOWN` | 57 |
| `VERIFIED_WORKING` | 534 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:12:17Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 66 ms | 2026-12-20T16:11:15Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 22 ms | 2026-12-20T16:10:26Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-20T16:14:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 473 ms | 2026-12-20T16:11:10Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 609 ms | 2026-12-20T16:10:26Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2026-12-20T16:12:37Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 715 ms | 2026-12-20T16:13:05Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 704 ms | 2026-12-20T16:14:20Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 690 ms | 2026-12-20T16:14:42Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 488 ms | 2026-12-20T16:14:49Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 490 ms | 2026-12-20T16:14:56Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2026-12-20T16:15:04Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 160 ms | 2026-12-20T16:15:09Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2026-12-20T16:15:15Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 208 ms | 2026-12-20T16:15:20Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 155 ms | 2026-12-20T16:15:26Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 343 ms | 2026-12-20T16:13:31Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 33 ms | 2026-12-20T16:13:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 42 ms | 2026-12-20T16:14:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 33 ms | 2026-12-20T16:14:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-20T16:13:31Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 38 ms | 2026-12-20T16:14:25Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 424 ms | 2026-12-20T16:13:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2026-12-20T16:10:40Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2026-12-20T16:10:40Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-20T16:12:45Z |  |
| 5 minut tishiny | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:17Z | connection error: ConnectError: All connection attempts failed |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 526 ms | 2026-12-20T16:09:56Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 1068 ms | 2026-12-20T16:12:18Z |  |
| 9 la Loma TV | `UNAVAILABLE` | 2 | 404 | 550 ms | 2026-12-20T16:10:26Z | HTTP 404 (stream not found) |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 465 ms | 2026-12-20T16:11:49Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:09:27Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 587 ms | 2026-12-20T16:10:56Z |  |
| Abai TV | `UNKNOWN` | 4 | 200 | 751 ms | 2026-12-20T16:13:40Z | request budget exhausted |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2026-12-20T16:09:27Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 175 ms | 2026-12-20T16:13:58Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:11:22Z | DNS resolution failed for vod2.abn.co.kr: [Errno -5] No address associated with hostname |
| ACN TV | `VERIFIED_WORKING` | 5 | 200 | 684 ms | 2026-12-20T16:09:59Z |  |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 175 ms | 2026-12-20T16:13:01Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:11:04Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 619 ms | 2026-12-20T16:13:02Z |  |
| Afontovo | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:18Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2026-12-20T16:15:31Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-20T16:15:36Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 720 ms | 2026-12-20T16:11:36Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-20T16:10:41Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 173 ms | 2026-12-20T16:09:27Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2026-12-20T16:14:28Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 155 ms | 2026-12-20T16:14:43Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 172 ms | 2026-12-20T16:13:59Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2026-12-20T16:13:45Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 366 ms | 2026-12-20T16:13:45Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 1473 ms | 2026-12-20T16:13:45Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 569 ms | 2026-12-20T16:12:03Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-20T16:10:56Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2026-12-20T16:11:05Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2026-12-20T16:09:28Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 242 ms | 2026-12-20T16:10:27Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:14:16Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 863 ms | 2026-12-20T16:09:30Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:13:37Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2026-12-20T16:11:56Z | 720p |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 871 ms | 2026-12-20T16:13:02Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 462 ms | 2026-12-20T16:10:41Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 1204 ms | 2026-12-20T16:12:19Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 676 ms | 2026-12-20T16:14:17Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 577 ms | 2026-12-20T16:14:47Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 680 ms | 2026-12-20T16:15:00Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 719 ms | 2026-12-20T16:15:07Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 1315 ms | 2026-12-20T16:15:17Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 927 ms | 2026-12-20T16:15:26Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 922 ms | 2026-12-20T16:15:38Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 2341 ms | 2026-12-20T16:15:59Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 1022 ms | 2026-12-20T16:16:10Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 558 ms | 2026-12-20T16:16:18Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2026-12-20T16:16:23Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 595 ms | 2026-12-20T16:16:29Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 827 ms | 2026-12-20T16:16:34Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 804 ms | 2026-12-20T16:16:40Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 714 ms | 2026-12-20T16:16:47Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 719 ms | 2026-12-20T16:16:53Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 561 ms | 2026-12-20T16:16:59Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 1022 ms | 2026-12-20T16:17:05Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 1124 ms | 2026-12-20T16:17:17Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2026-12-20T16:17:12Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 569 ms | 2026-12-20T16:17:24Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 981 ms | 2026-12-20T16:17:30Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2026-12-20T16:17:37Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 629 ms | 2026-12-20T16:17:44Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 1439 ms | 2026-12-20T16:17:50Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 845 ms | 2026-12-20T16:17:58Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2026-12-20T16:18:04Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 758 ms | 2026-12-20T16:18:10Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 683 ms | 2026-12-20T16:18:16Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:17Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:13:31Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2026-12-20T16:10:15Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-20T16:11:18Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 1014 ms | 2026-12-20T16:13:39Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 436 ms | 2026-12-20T16:13:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 435 ms | 2026-12-20T16:14:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:12:40Z | no response within 10s |
| Asharq News | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:38Z | connection error: ConnectError: All connection attempts failed |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:11:32Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 855 ms | 2026-12-20T16:12:19Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 1023 ms | 2026-12-20T16:14:16Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 357 ms | 2026-12-20T16:12:55Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 526 ms | 2026-12-20T16:10:27Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2026-12-20T16:13:05Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 244 ms | 2026-12-20T16:11:59Z | 1080p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 1078 ms | 2026-12-20T16:13:46Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 1017 ms | 2026-12-20T16:14:27Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:10:50Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2026-12-20T16:14:07Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 44 ms | 2026-12-20T16:10:10Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2026-12-20T16:11:10Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2026-12-20T16:11:11Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 545 ms | 2026-12-20T16:13:06Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2026-12-20T16:09:51Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 801 ms | 2026-12-20T16:10:02Z |  |
| Bailen TV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:10:28Z | no response within 10s |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 217 ms | 2026-12-20T16:09:34Z | 1080p |
| Balabol | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:16Z | connection error: ConnectError: All connection attempts failed |
| Balapan | `UNKNOWN` | 4 | 200 | 843 ms | 2026-12-20T16:13:40Z | request budget exhausted |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 572 ms | 2026-12-20T16:09:37Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 1016 ms | 2026-12-20T16:12:04Z |  |
| BATV Government TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:18Z | connection error: ConnectError: All connection attempts failed |
| BATV | `UNKNOWN` | 2 | 403 | 26 ms | 2026-12-20T16:13:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2026-12-20T16:13:01Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 514 ms | 2026-12-20T16:11:49Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2026-12-20T16:09:39Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 861 ms | 2026-12-20T16:12:00Z | 450p |
| BIG Civic Channel | `UNKNOWN` | 2 | 403 | 22 ms | 2026-12-20T16:13:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 714 ms | 2026-12-20T16:13:15Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 710 ms | 2026-12-20T16:14:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:10:54Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Kids | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:14:07Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Lifestyle | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:14:30Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 156 ms | 2026-12-20T16:12:55Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 94 ms | 2026-12-20T16:13:07Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2026-12-20T16:13:57Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1452 ms | 2026-12-20T16:13:17Z |  |
| Bonce TV | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2026-12-20T16:10:11Z | 480p |
| Botflix News Network | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:07Z | connection error: ConnectError: All connection attempts failed |
| Botflix Radioo | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:19Z | connection error: ConnectError: All connection attempts failed |
| Botflix TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:38Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 442 ms | 2026-12-20T16:14:02Z | 1080p |
| BR Fernsehen Süd | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-20T16:14:32Z | 1080p |
| BTB Info | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:01Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| BTB | `INVALID_STREAM` | 3 | 200 | 565 ms | 2026-12-20T16:12:01Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 63 ms | 2026-12-20T16:10:10Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:09:56Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 732 ms | 2026-12-20T16:10:28Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 685 ms | 2026-12-20T16:11:36Z | 720p |
| BX Arts | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:27Z | connection error: ConnectError: All connection attempts failed |
| BX Culture | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:57Z | connection error: ConnectError: All connection attempts failed |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 695 ms | 2026-12-20T16:13:16Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 104 ms | 2026-12-20T16:11:48Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 21 ms | 2026-12-20T16:15:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 598 ms | 2026-12-20T16:09:30Z |  |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 324 ms | 2026-12-20T16:12:03Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 224 ms | 2026-12-20T16:10:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 622 ms | 2026-12-20T16:10:29Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:11:49Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2026-12-20T16:10:21Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:10:10Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 872 ms | 2026-12-20T16:09:47Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 152 ms | 2026-12-20T16:13:15Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2026-12-20T16:11:44Z | no response within 10s |
| Canal Once | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2026-12-20T16:13:43Z | 1080p |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 683 ms | 2026-12-20T16:10:29Z | 360p |
| Canal Pulpo TV | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-20T16:09:30Z |  |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 528 ms | 2026-12-20T16:09:47Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:11:16Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2026-12-20T16:13:43Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-20T16:13:07Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 32 ms | 2026-12-20T16:13:59Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 149 ms | 2026-12-20T16:13:08Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2026-12-20T16:10:03Z | 600p |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 492 ms | 2026-12-20T16:14:01Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-20T16:13:02Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2026-12-20T16:14:00Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 490 ms | 2026-12-20T16:10:03Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 195 ms | 2026-12-20T16:10:03Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-20T16:10:03Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 643 ms | 2026-12-20T16:10:05Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 237 ms | 2026-12-20T16:10:05Z |  |
| Chamber TV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:13:40Z | no response within 10s |
| Channel 7 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:42Z | connection error: ConnectError: All connection attempts failed |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2026-12-20T16:11:06Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 1034 ms | 2026-12-20T16:10:57Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 214 ms | 2026-12-20T16:13:58Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 3155 ms | 2026-12-20T16:12:42Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2026-12-20T16:10:06Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 465 ms | 2026-12-20T16:12:46Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:14:08Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 182 ms | 2026-12-20T16:09:45Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 265 ms | 2026-12-20T16:09:49Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNKNOWN` | 2 | 403 | 19 ms | 2026-12-20T16:13:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 584 ms | 2026-12-20T16:09:38Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 622 ms | 2026-12-20T16:10:51Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 90 ms | 2026-12-20T16:09:52Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2026-12-20T16:14:00Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 251 ms | 2026-12-20T16:14:28Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2026-12-20T16:14:43Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 50 ms | 2026-12-20T16:15:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2026-12-20T16:10:31Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 24 ms | 2026-12-20T16:13:58Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 44 ms | 2026-12-20T16:13:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `UNKNOWN` | 2 | 403 | 71 ms | 2026-12-20T16:13:58Z | HTTP 403 forbidden (could be regional limits or access control) |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 531 ms | 2026-12-20T16:14:04Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 577 ms | 2026-12-20T16:14:30Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 475 ms | 2026-12-20T16:14:44Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 515 ms | 2026-12-20T16:14:54Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 494 ms | 2026-12-20T16:15:01Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 630 ms | 2026-12-20T16:11:41Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | 503 | 11 ms | 2026-12-20T16:13:23Z | HTTP 503 (server error) |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 327 ms | 2026-12-20T16:13:08Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 347 ms | 2026-12-20T16:14:20Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-20T16:14:40Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:09:34Z | connection error: ConnectError: All connection attempts failed |
| CTB Perth Movies Channel | `TIMEOUT` | 2 | – | – | 2026-12-20T16:09:34Z | no response within 10s |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 260 ms | 2026-12-20T16:09:45Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2026-12-20T16:09:40Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2026-12-20T16:12:39Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 776 ms | 2026-12-20T16:12:21Z |  |
| Das Erste | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:26Z | connection error: ConnectError: All connection attempts failed |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 602 ms | 2026-12-20T16:10:16Z | 1080p |
| DBS TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:31Z | connection error: ConnectError: All connection attempts failed |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2026-12-20T16:13:08Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-20T16:14:19Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 966 ms | 2026-12-20T16:10:54Z |  |
| Detroit Channel 10 | `UNKNOWN` | 2 | 403 | 101 ms | 2026-12-20T16:13:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 21 | `UNKNOWN` | 2 | 403 | 79 ms | 2026-12-20T16:14:19Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 22 | `UNKNOWN` | 2 | 403 | 24 ms | 2026-12-20T16:14:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 68 | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-20T16:14:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 698 ms | 2026-12-20T16:09:43Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 113 ms | 2026-12-20T16:14:38Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2026-12-20T16:14:47Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 741 ms | 2026-12-20T16:12:42Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 809 ms | 2026-12-20T16:14:17Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 756 ms | 2026-12-20T16:14:40Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 742 ms | 2026-12-20T16:14:54Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2026-12-20T16:15:03Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 742 ms | 2026-12-20T16:15:10Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 800 ms | 2026-12-20T16:15:18Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2026-12-20T16:15:26Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 789 ms | 2026-12-20T16:15:35Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 790 ms | 2026-12-20T16:15:43Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 784 ms | 2026-12-20T16:15:51Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2026-12-20T16:15:59Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 740 ms | 2026-12-20T16:16:07Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2026-12-20T16:16:15Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 744 ms | 2026-12-20T16:16:23Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1064 ms | 2026-12-20T16:10:06Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 1104 ms | 2026-12-20T16:12:06Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2026-12-20T16:09:54Z | 1080p |
| DR1 | `GEO_RESTRICTED` | 2 | 403 | 472 ms | 2026-12-20T16:13:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| DT Play | `VERIFIED_WORKING` | 5 | 200 | 821 ms | 2026-12-20T16:09:45Z |  |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 1048 ms | 2026-12-20T16:11:59Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 895 ms | 2026-12-20T16:13:03Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2026-12-20T16:11:44Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2026-12-20T16:13:26Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 22 ms | 2026-12-20T16:13:24Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2026-12-20T16:13:24Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 783 ms | 2026-12-20T16:11:19Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 1076 ms | 2026-12-20T16:14:09Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2026-12-20T16:11:22Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 731 ms | 2026-12-20T16:14:11Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2026-12-20T16:15:05Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2026-12-20T16:14:37Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2026-12-20T16:14:58Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2026-12-20T16:14:48Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 966 ms | 2026-12-20T16:11:56Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 485 ms | 2026-12-20T16:12:46Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 633 ms | 2026-12-20T16:12:49Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 226 ms | 2026-12-20T16:14:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-20T16:10:21Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2026-12-20T16:10:34Z | 1080p |
| eldo.TV | `VERIFIED_WORKING` | 5 | 200 | 192 ms | 2026-12-20T16:11:33Z |  |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 674 ms | 2026-12-20T16:10:14Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 719 ms | 2026-12-20T16:13:19Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 748 ms | 2026-12-20T16:12:44Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 3553 ms | 2026-12-20T16:12:07Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 34 ms | 2026-12-20T16:14:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2026-12-20T16:13:31Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2026-12-20T16:14:24Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 869 ms | 2026-12-20T16:14:03Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 871 ms | 2026-12-20T16:10:25Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 874 ms | 2026-12-20T16:14:33Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2026-12-20T16:14:34Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2026-12-20T16:14:45Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 448 ms | 2026-12-20T16:14:57Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 230 ms | 2026-12-20T16:15:19Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2026-12-20T16:15:25Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 576 ms | 2026-12-20T16:15:09Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2026-12-20T16:14:07Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2026-12-20T16:15:13Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 263 ms | 2026-12-20T16:10:41Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 477 ms | 2026-12-20T16:15:04Z | 720p |
| Farra Play | `UNAVAILABLE` | 2 | 404 | 319 ms | 2026-12-20T16:12:04Z | HTTP 404 (stream not found) |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 557 ms | 2026-12-20T16:09:29Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:10:16Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 175 ms | 2026-12-20T16:13:09Z | 1080p |
| FNX | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:58Z | connection error: ConnectError: All connection attempts failed |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 807 ms | 2026-12-20T16:14:12Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 225 ms | 2026-12-20T16:13:30Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:57Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 466 ms | 2026-12-20T16:11:46Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 88 ms | 2026-12-20T16:13:09Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2026-12-20T16:13:09Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 608 ms | 2026-12-20T16:14:48Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 203 ms | 2026-12-20T16:13:32Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2026-12-20T16:14:41Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 704 ms | 2026-12-20T16:14:23Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 626 ms | 2026-12-20T16:11:55Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 1278 ms | 2026-12-20T16:09:32Z |  |
| Fun Vision | `UNAVAILABLE` | 3 | 200 | 1031 ms | 2026-12-20T16:13:18Z | variant playlist: HTTP 404 (stream not found) |
| FX 1 | `TIMEOUT` | 2 | – | – | 2026-12-20T16:11:11Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2026-12-20T16:11:12Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 179 ms | 2026-12-20T16:11:47Z | 720p |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2026-12-20T16:13:30Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2026-12-20T16:13:10Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2026-12-20T16:14:23Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2026-12-20T16:14:50Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:56Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 617 ms | 2026-12-20T16:10:34Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2026-12-20T16:12:22Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 860 ms | 2026-12-20T16:12:22Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 446 ms | 2026-12-20T16:12:50Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 707 ms | 2026-12-20T16:10:06Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 671 ms | 2026-12-20T16:10:59Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2026-12-20T16:13:55Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 921 ms | 2026-12-20T16:09:54Z | 720p |
| Harbin Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 758 ms | 2026-12-20T16:10:08Z |  |
| Harbin Movie Channel | `VERIFIED_WORKING` | 5 | 200 | 813 ms | 2026-12-20T16:14:02Z |  |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:09:44Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNKNOWN` | 2 | 403 | 19 ms | 2026-12-20T16:13:58Z | HTTP 403 forbidden (could be regional limits or access control) |
| HKTV | `GEO_RESTRICTED` | 2 | 403 | 35 ms | 2026-12-20T16:13:10Z | HTTP 403 for a stream known or hinted to be region-limited |
| HLAJ-DTV | `UNAVAILABLE` | 2 | 404 | 741 ms | 2026-12-20T16:11:22Z | HTTP 404 (stream not found) |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 828 ms | 2026-12-20T16:11:23Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1324 ms | 2026-12-20T16:11:23Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:11:24Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 801 ms | 2026-12-20T16:11:24Z | 720p |
| HLDG-DTV | `UNKNOWN` | 2 | 403 | 621 ms | 2026-12-20T16:11:24Z | HTTP 403 forbidden (could be regional limits or access control) |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 797 ms | 2026-12-20T16:11:24Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 948 ms | 2026-12-20T16:11:25Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1892 ms | 2026-12-20T16:11:25Z |  |
| HOY TV | `GEO_RESTRICTED` | 2 | 403 | 35 ms | 2026-12-20T16:13:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 415 ms | 2026-12-20T16:11:57Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 533 ms | 2026-12-20T16:10:34Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 625 ms | 2026-12-20T16:10:08Z |  |
| Hunedoara 1 | `TIMEOUT` | 2 | – | – | 2026-12-20T16:12:07Z | no response within 10s |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 677 ms | 2026-12-20T16:10:13Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 556 ms | 2026-12-20T16:12:57Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1354 ms | 2026-12-20T16:10:59Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2026-12-20T16:10:47Z |  |
| ICONE TV | `VERIFIED_WORKING` | 5 | 200 | 1277 ms | 2026-12-20T16:09:44Z |  |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:09:35Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2026-12-20T16:13:04Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 618 ms | 2026-12-20T16:12:50Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 1760 ms | 2026-12-20T16:10:47Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2026-12-20T16:12:07Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2026-12-20T16:14:15Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-20T16:13:35Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 353 ms | 2026-12-20T16:11:00Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2026-12-20T16:10:34Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 1338 ms | 2026-12-20T16:12:07Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 924 ms | 2026-12-20T16:10:46Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 477 ms | 2026-12-20T16:13:04Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:14:31Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 718 ms | 2026-12-20T16:12:58Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 854 ms | 2026-12-20T16:12:24Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:14:43Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:14:48Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 601 ms | 2026-12-20T16:09:31Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 837 ms | 2026-12-20T16:14:34Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 668 ms | 2026-12-20T16:10:14Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 604 ms | 2026-12-20T16:10:08Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 730 ms | 2026-12-20T16:11:50Z |  |
| Jingmen Comprehensive News Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:10:08Z | connection error: ConnectError: All connection attempts failed |
| Jogja TV | `UNAVAILABLE` | 2 | 404 | 1110 ms | 2026-12-20T16:10:54Z | HTTP 404 (stream not found) |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 700 ms | 2026-12-20T16:11:15Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 443 ms | 2026-12-20T16:10:10Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 1222 ms | 2026-12-20T16:11:17Z |  |
| Kan 11 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:34Z | connection error: ConnectError: All connection attempts failed |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:09:38Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 670 ms | 2026-12-20T16:13:55Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 663 ms | 2026-12-20T16:11:41Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 700 ms | 2026-12-20T16:12:08Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 532 ms | 2026-12-20T16:13:01Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 752 ms | 2026-12-20T16:13:36Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:10:02Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2026-12-20T16:13:27Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2026-12-20T16:09:49Z |  |
| Kriti TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:32Z | connection error: ConnectError: All connection attempts failed |
| KTK | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:29Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 948 ms | 2026-12-20T16:11:26Z | 1080p |
| KTV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:01Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 314 ms | 2026-12-20T16:12:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2026-12-20T16:13:32Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2026-12-20T16:14:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 22 ms | 2026-12-20T16:14:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2026-12-20T16:14:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 27 ms | 2026-12-20T16:15:01Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 22 ms | 2026-12-20T16:10:35Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-20T16:14:04Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 24 ms | 2026-12-20T16:13:31Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2026-12-20T16:11:57Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 33 ms | 2026-12-20T16:14:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| Laboral TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:09:51Z | DNS resolution failed for tv.laboralsst.com.br: [Errno -2] Name or service not known |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 181 ms | 2026-12-20T16:13:10Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 923 ms | 2026-12-20T16:13:16Z | 1080p |
| Larivision TV | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2026-12-20T16:10:23Z |  |
| Laura Dave Media TV | `UNAVAILABLE` | 4 | 200 | 670 ms | 2026-12-20T16:10:02Z | segment: HTTP 404 (stream not found) |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 150 ms | 2026-12-20T16:13:10Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2026-12-20T16:10:42Z | 720p |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:40Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 2298 ms | 2026-12-20T16:10:48Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2026-12-20T16:09:56Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 182 ms | 2026-12-20T16:13:10Z | HTTP 404 (stream not found) |
| LIVExLIVE | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:11Z | connection error: ConnectError: All connection attempts failed |
| Love TV | `UNAVAILABLE` | 2 | 404 | 470 ms | 2026-12-20T16:14:44Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2026-12-20T16:11:32Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 229 ms | 2026-12-20T16:14:12Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2026-12-20T16:14:35Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 83 ms | 2026-12-20T16:14:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 16 ms | 2026-12-20T16:14:52Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:11:33Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 627 ms | 2026-12-20T16:13:40Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 583 ms | 2026-12-20T16:10:23Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 534 ms | 2026-12-20T16:11:33Z | 720p |
| M-Net HD | `UNAVAILABLE` | 2 | 500 | 488 ms | 2026-12-20T16:11:43Z | HTTP 500 (server error) |
| M-Net Info | `UNAVAILABLE` | 2 | 500 | 657 ms | 2026-12-20T16:14:12Z | HTTP 500 (server error) |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 533 ms | 2026-12-20T16:11:43Z | unexpected content type text/html |
| M-Net Sport | `UNAVAILABLE` | 2 | 500 | 640 ms | 2026-12-20T16:14:34Z | HTTP 500 (server error) |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2026-12-20T16:11:46Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 39 ms | 2026-12-20T16:10:35Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 240 ms | 2026-12-20T16:10:18Z | HTTP 403 forbidden (could be regional limits or access control) |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 664 ms | 2026-12-20T16:09:37Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 250 ms | 2026-12-20T16:13:16Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 548 ms | 2026-12-20T16:09:51Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2026-12-20T16:12:43Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 410 ms | 2026-12-20T16:13:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 423 ms | 2026-12-20T16:13:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 433 ms | 2026-12-20T16:13:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `UNAVAILABLE` | 2 | 404 | 374 ms | 2026-12-20T16:09:31Z | HTTP 404 (stream not found) |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2026-12-20T16:11:12Z |  |
| Metaleitor TV | `UNKNOWN` | 2 | 403 | 309 ms | 2026-12-20T16:14:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 802 ms | 2026-12-20T16:09:55Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2026-12-20T16:11:57Z |  |
| Mir Belogorya | `VERIFIED_WORKING` | 5 | 200 | 838 ms | 2026-12-20T16:12:27Z | 1080p |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 1601 ms | 2026-12-20T16:11:44Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 1882 ms | 2026-12-20T16:14:12Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 674 ms | 2026-12-20T16:14:39Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 675 ms | 2026-12-20T16:14:51Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2026-12-20T16:12:51Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 641 ms | 2026-12-20T16:11:37Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 642 ms | 2026-12-20T16:14:12Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 1093 ms | 2026-12-20T16:11:37Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 542 ms | 2026-12-20T16:10:11Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 606 ms | 2026-12-20T16:11:36Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 1319 ms | 2026-12-20T16:10:52Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 789 ms | 2026-12-20T16:12:44Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 662 ms | 2026-12-20T16:11:21Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 437 ms | 2026-12-20T16:13:11Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 504 ms | 2026-12-20T16:10:46Z | 1080p |
| Nanduti | `UNKNOWN` | 2 | 403 | 99 ms | 2026-12-20T16:12:04Z | HTTP 403 forbidden (could be regional limits or access control) |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 952 ms | 2026-12-20T16:12:28Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 852 ms | 2026-12-20T16:10:39Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 833 ms | 2026-12-20T16:14:50Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2026-12-20T16:12:09Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2026-12-20T16:13:11Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 233 ms | 2026-12-20T16:14:21Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 233 ms | 2026-12-20T16:14:40Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 940 ms | 2026-12-20T16:13:12Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 475 ms | 2026-12-20T16:10:39Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2026-12-20T16:10:18Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:03Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Niedersachsen | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:29Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Schleswig-Holstein | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:43Z | connection error: ConnectError: All connection attempts failed |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 76 ms | 2026-12-20T16:13:35Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2026-12-20T16:13:35Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 690 ms | 2026-12-20T16:14:02Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 717 ms | 2026-12-20T16:10:10Z |  |
| Nevskiy | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:37Z | connection error: ConnectError: All connection attempts failed |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2026-12-20T16:09:29Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 951 ms | 2026-12-20T16:11:47Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 92 ms | 2026-12-20T16:13:39Z | 720p |
| NickOnline | `INVALID_STREAM` | 3 | 218 | 373 ms | 2026-12-20T16:09:51Z | manifest: body does not start with #EXTM3U |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 1316 ms | 2026-12-20T16:10:40Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 1063 ms | 2026-12-20T16:13:30Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 483 ms | 2026-12-20T16:09:46Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 886 ms | 2026-12-20T16:12:12Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 96 ms | 2026-12-20T16:13:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 850 ms | 2026-12-20T16:10:20Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 55 ms | 2026-12-20T16:14:20Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 162 ms | 2026-12-20T16:14:38Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 63 ms | 2026-12-20T16:14:46Z |  |
| NTD TV | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2026-12-20T16:13:12Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 33 ms | 2026-12-20T16:12:42Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 41 ms | 2026-12-20T16:14:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 38 ms | 2026-12-20T16:14:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 36 ms | 2026-12-20T16:14:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2026-12-20T16:10:35Z | 1080p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-20T16:10:35Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 1240 ms | 2026-12-20T16:10:20Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 622 ms | 2026-12-20T16:10:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 592 ms | 2026-12-20T16:14:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 1231 ms | 2026-12-20T16:11:00Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 682 ms | 2026-12-20T16:11:58Z | 1080p |
| ONE | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:30Z | connection error: ConnectError: All connection attempts failed |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 203 ms | 2026-12-20T16:14:48Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2026-12-20T16:12:58Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 1004 ms | 2026-12-20T16:09:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 666 ms | 2026-12-20T16:09:27Z |  |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 643 ms | 2026-12-20T16:09:27Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2026-12-20T16:09:56Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 1024 ms | 2026-12-20T16:11:27Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 442 ms | 2026-12-20T16:11:13Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 816 ms | 2026-12-20T16:11:31Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 996 ms | 2026-12-20T16:10:45Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 316 ms | 2026-12-20T16:13:12Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 251 ms | 2026-12-20T16:09:54Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 934 ms | 2026-12-20T16:12:04Z | 1080p |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 547 ms | 2026-12-20T16:14:02Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 548 ms | 2026-12-20T16:10:56Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2026-12-20T16:14:47Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 116 ms | 2026-12-20T16:14:56Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2026-12-20T16:14:21Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 111 ms | 2026-12-20T16:14:40Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2026-12-20T16:13:12Z | 720p |
| PBS | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:12Z | connection error: ConnectError: All connection attempts failed |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 943 ms | 2026-12-20T16:11:16Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 999 ms | 2026-12-20T16:14:09Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 538 ms | 2026-12-20T16:14:35Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2026-12-20T16:12:58Z | no response within 10s |
| Perviy otdel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:45Z | connection error: ConnectError: All connection attempts failed |
| Pes | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:50Z | connection error: ConnectError: All connection attempts failed |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 512 ms | 2026-12-20T16:13:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:46Z | connection error: ConnectError: All connection attempts failed |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2026-12-20T16:09:27Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 1348 ms | 2026-12-20T16:10:14Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 1665 ms | 2026-12-20T16:12:51Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 1712 ms | 2026-12-20T16:14:17Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 1726 ms | 2026-12-20T16:14:42Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 1159 ms | 2026-12-20T16:14:58Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 1147 ms | 2026-12-20T16:15:07Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 1146 ms | 2026-12-20T16:15:14Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 1159 ms | 2026-12-20T16:15:21Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 554 ms | 2026-12-20T16:11:17Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2026-12-20T16:11:01Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 563 ms | 2026-12-20T16:11:38Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:39Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 284 ms | 2026-12-20T16:13:46Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2026-12-20T16:14:27Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2026-12-20T16:14:43Z |  |
| Qmusic | `VERIFIED_WORKING` | 5 | 200 | 674 ms | 2026-12-20T16:11:50Z | 1080p |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2026-12-20T16:11:30Z | no response within 10s |
| QPVN | `VERIFIED_WORKING` | 5 | 200 | 940 ms | 2026-12-20T16:13:16Z | 1080p |
| QTV Gambia | `TIMEOUT` | 2 | – | – | 2026-12-20T16:10:45Z | no response within 10s |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2026-12-20T16:12:41Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-20T16:14:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 777 ms | 2026-12-20T16:11:51Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2026-12-20T16:10:49Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 731 ms | 2026-12-20T16:11:16Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 580 ms | 2026-12-20T16:09:58Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2026-12-20T16:11:51Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 727 ms | 2026-12-20T16:12:01Z | 1080p |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 212 ms | 2026-12-20T16:15:13Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 228 ms | 2026-12-20T16:14:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 231 ms | 2026-12-20T16:11:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 232 ms | 2026-12-20T16:11:16Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 400 ms | 2026-12-20T16:14:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 218 ms | 2026-12-20T16:14:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 300 ms | 2026-12-20T16:14:56Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:38Z | connection error: ConnectError: All connection attempts failed |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 196 ms | 2026-12-20T16:14:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 188 ms | 2026-12-20T16:15:11Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 189 ms | 2026-12-20T16:15:12Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 559 ms | 2026-12-20T16:14:32Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 220 ms | 2026-12-20T16:15:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:10:53Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 256 ms | 2026-12-20T16:13:12Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 414 ms | 2026-12-20T16:13:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 411 ms | 2026-12-20T16:13:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `VERIFIED_WORKING` | 5 | 200 | 934 ms | 2026-12-20T16:12:28Z | 576p |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 190 ms | 2026-12-20T16:13:13Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 574 ms | 2026-12-20T16:12:09Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 299 ms | 2026-12-20T16:09:27Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 1222 ms | 2026-12-20T16:13:27Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 906 ms | 2026-12-20T16:10:45Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-20T16:14:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 466 ms | 2026-12-20T16:14:59Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 193 ms | 2026-12-20T16:13:33Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 86 ms | 2026-12-20T16:13:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:33Z | connection error: ConnectError: All connection attempts failed |
| RTL Tele Letzebuerg | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:34Z | connection error: ConnectError: All connection attempts failed |
| RTL Web Radio TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:35Z | connection error: ConnectError: All connection attempts failed |
| RTL Zwee | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:11Z | connection error: ConnectError: All connection attempts failed |
| RTM+ | `TIMEOUT` | 2 | – | – | 2026-12-20T16:10:15Z | no response within 10s |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 1343 ms | 2026-12-20T16:09:39Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 1346 ms | 2026-12-20T16:09:39Z | 480p |
| RTRS plus | `VERIFIED_WORKING` | 5 | 200 | 973 ms | 2026-12-20T16:09:36Z | 720p |
| RTRS TV | `UNAVAILABLE` | 2 | 404 | 635 ms | 2026-12-20T16:09:36Z | HTTP 404 (stream not found) |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2026-12-20T16:11:51Z | 1080p |
| RTV Noord | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2026-12-20T16:13:44Z | 1080p |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 747 ms | 2026-12-20T16:12:12Z |  |
| RTV Utrecht | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:45Z | connection error: ConnectError: All connection attempts failed |
| RTV Zenica | `UNAVAILABLE` | 2 | 404 | 843 ms | 2026-12-20T16:09:37Z | HTTP 404 (stream not found) |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 906 ms | 2026-12-20T16:12:30Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2026-12-20T16:11:07Z | 1080p |
| S4C | `GEO_RESTRICTED` | 2 | 403 | 87 ms | 2026-12-20T16:13:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 663 ms | 2026-12-20T16:10:54Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 1049 ms | 2026-12-20T16:12:31Z | 1080p |
| Samarra TV | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2026-12-20T16:11:07Z | 576p |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 948 ms | 2026-12-20T16:13:34Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 1181 ms | 2026-12-20T16:14:26Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 527 ms | 2026-12-20T16:09:55Z |  |
| Señal Colombia | `VERIFIED_WORKING` | 5 | 200 | 114 ms | 2026-12-20T16:13:23Z |  |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 479 ms | 2026-12-20T16:13:39Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 1062 ms | 2026-12-20T16:12:09Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 568 ms | 2026-12-20T16:09:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 345 ms | 2026-12-20T16:13:13Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:09:27Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2026-12-20T16:11:09Z | 1080p |
| Shandong TV Life Channel | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-20T16:10:10Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shandong TV Qilu Channel | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-20T16:14:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 950 ms | 2026-12-20T16:12:32Z | 1080p |
| Shef | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:57Z | connection error: ConnectError: All connection attempts failed |
| Sheffield Live TV | `UNAVAILABLE` | 2 | 404 | 500 ms | 2026-12-20T16:13:04Z | HTTP 404 (stream not found) |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2026-12-20T16:10:50Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 275 ms | 2026-12-20T16:09:35Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 854 ms | 2026-12-20T16:10:13Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 1198 ms | 2026-12-20T16:12:58Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 672 ms | 2026-12-20T16:14:01Z |  |
| Skoraya pomoshch | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:15:02Z | connection error: ConnectError: All connection attempts failed |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-20T16:09:27Z | 1080p |
| Sky News Arabia Vertical | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:09:27Z | connection error: ConnectError: All connection attempts failed |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 203 ms | 2026-12-20T16:12:55Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 1386 ms | 2026-12-20T16:11:14Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 222 ms | 2026-12-20T16:09:58Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2026-12-20T16:10:46Z |  |
| Sonovision | `UNAVAILABLE` | 2 | 404 | 923 ms | 2026-12-20T16:10:23Z | HTTP 404 (stream not found) |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 919 ms | 2026-12-20T16:14:58Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:52Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:58Z | connection error: ConnectError: All connection attempts failed |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 491 ms | 2026-12-20T16:13:32Z |  |
| Stingray Classica | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:09:55Z | connection error: ConnectError: All connection attempts failed |
| Stingray DJAZZ | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:00Z | connection error: ConnectError: All connection attempts failed |
| Stingray Everything '80s | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:28Z | connection error: ConnectError: All connection attempts failed |
| Stingray Hit List | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:42Z | connection error: ConnectError: All connection attempts failed |
| Stingray Holidayscapes | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:50Z | connection error: ConnectError: All connection attempts failed |
| Stingray Karaoke | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:56Z | connection error: ConnectError: All connection attempts failed |
| Stingray Naturescape | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:15:01Z | connection error: ConnectError: All connection attempts failed |
| Stingray Nothin' But 90s | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:15:03Z | connection error: ConnectError: All connection attempts failed |
| Stingray Smooth Jazz | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:15:04Z | connection error: ConnectError: All connection attempts failed |
| Stingray Soul Storm | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:15:06Z | connection error: ConnectError: All connection attempts failed |
| Stingray The Spa | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:15:08Z | connection error: ConnectError: All connection attempts failed |
| Stingray Today's K-Pop | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:15:10Z | connection error: ConnectError: All connection attempts failed |
| STOU Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:43Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Streekstad Central | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:53Z | connection error: ConnectError: All connection attempts failed |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 539 ms | 2026-12-20T16:14:30Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 882 ms | 2026-12-20T16:14:00Z |  |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 78 ms | 2026-12-20T16:13:52Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 79 ms | 2026-12-20T16:14:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 86 ms | 2026-12-20T16:14:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:09:33Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV Australian | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:59Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV European | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:27Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 430 ms | 2026-12-20T16:13:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 436 ms | 2026-12-20T16:13:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 30 ms | 2026-12-20T16:14:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 824 ms | 2026-12-20T16:09:31Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 499 ms | 2026-12-20T16:13:26Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 477 ms | 2026-12-20T16:11:32Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 210 ms | 2026-12-20T16:13:16Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 375 ms | 2026-12-20T16:14:07Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2026-12-20T16:14:32Z | 720p |
| TBCN | `UNKNOWN` | 2 | 403 | 25 ms | 2026-12-20T16:13:13Z | HTTP 403 forbidden (could be regional limits or access control) |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 1084 ms | 2026-12-20T16:11:28Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2026-12-20T16:12:15Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2026-12-20T16:14:14Z | no response within 10s |
| TDM Information | `TIMEOUT` | 2 | – | – | 2026-12-20T16:14:44Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2026-12-20T16:15:52Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2026-12-20T16:15:06Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2026-12-20T16:15:29Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2026-12-20T16:10:35Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 3558 ms | 2026-12-20T16:12:09Z |  |
| Tele7music | `UNKNOWN` | 2 | – | – | 2026-12-20T16:12:10Z | DNS resolution failed for live.tele7music.ro: [Errno -5] No address associated with hostna |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 572 ms | 2026-12-20T16:10:50Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 25 ms | 2026-12-20T16:15:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:10:44Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 878 ms | 2026-12-20T16:12:58Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:59Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 24 ms | 2026-12-20T16:13:31Z | HTTP 400 |
| TeleMia Extra | `VERIFIED_WORKING` | 5 | 200 | 634 ms | 2026-12-20T16:14:08Z |  |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 619 ms | 2026-12-20T16:11:16Z |  |
| Telemotril | `VERIFIED_WORKING` | 5 | 200 | 554 ms | 2026-12-20T16:10:36Z | 1080p |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 1338 ms | 2026-12-20T16:11:17Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 204 ms | 2026-12-20T16:13:14Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2026-12-20T16:09:37Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 686 ms | 2026-12-20T16:12:01Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 3253 ms | 2026-12-20T16:12:12Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 606 ms | 2026-12-20T16:11:39Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:11:17Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2026-12-20T16:12:52Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 1719 ms | 2026-12-20T16:13:16Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 770 ms | 2026-12-20T16:12:44Z | 1080p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 205 ms | 2026-12-20T16:14:29Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 757 ms | 2026-12-20T16:11:01Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 1057 ms | 2026-12-20T16:10:53Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 545 ms | 2026-12-20T16:10:37Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 613 ms | 2026-12-20T16:14:18Z | HTTP 401 (authentication required) |
| TJK TV | `VERIFIED_WORKING` | 5 | 200 | 1070 ms | 2026-12-20T16:12:52Z | 1080p |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2026-12-20T16:10:46Z |  |
| Today Radio | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:14:11Z | connection error: ConnectError: All connection attempts failed |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 35 ms | 2026-12-20T16:14:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 235 ms | 2026-12-20T16:12:44Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 413 ms | 2026-12-20T16:11:43Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 1281 ms | 2026-12-20T16:14:09Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2026-12-20T16:11:59Z | 1080p |
| TRT 1 | `VERIFIED_WORKING` | 5 | 200 | 626 ms | 2026-12-20T16:13:52Z | 1440p |
| TRT 2 | `UNKNOWN` | 2 | 403 | 79 ms | 2026-12-20T16:13:55Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Arabi | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:53Z | connection error: ConnectError: All connection attempts failed |
| TRT Avaz | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:55Z | connection error: ConnectError: All connection attempts failed |
| TRT Belgesel | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:53Z | connection error: ConnectError: All connection attempts failed |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 233 ms | 2026-12-20T16:13:53Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 667 ms | 2026-12-20T16:13:54Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 660 ms | 2026-12-20T16:13:56Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `VERIFIED_WORKING` | 5 | 200 | 655 ms | 2026-12-20T16:13:56Z | 720p |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2026-12-20T16:13:53Z | 1440p |
| TRT Kurdî | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:56Z | connection error: ConnectError: All connection attempts failed |
| TRT Müzik | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:53Z | connection error: ConnectError: All connection attempts failed |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 78 ms | 2026-12-20T16:13:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:57Z | connection error: ConnectError: All connection attempts failed |
| TRT World | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:52Z | connection error: ConnectError: All connection attempts failed |
| TSV | `UNKNOWN` | 2 | 403 | 1142 ms | 2026-12-20T16:11:39Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 745 ms | 2026-12-20T16:12:53Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2026-12-20T16:10:21Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 246 ms | 2026-12-20T16:13:18Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 38 ms | 2026-12-20T16:11:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:09:51Z | no response within 10s |
| TV Câmara | `VERIFIED_WORKING` | 5 | 200 | 1329 ms | 2026-12-20T16:13:18Z | 1080p |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 946 ms | 2026-12-20T16:10:23Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 898 ms | 2026-12-20T16:09:51Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2026-12-20T16:12:54Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 523 ms | 2026-12-20T16:12:16Z | 1080p |
| TV Legislativa | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:10:24Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 709 ms | 2026-12-20T16:12:40Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 503 ms | 2026-12-20T16:11:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 919 ms | 2026-12-20T16:12:16Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 748 ms | 2026-12-20T16:12:32Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 190 ms | 2026-12-20T16:11:54Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 827 ms | 2026-12-20T16:09:58Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 686 ms | 2026-12-20T16:09:39Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 900 ms | 2026-12-20T16:13:19Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:09:31Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2026-12-20T16:12:36Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 677 ms | 2026-12-20T16:13:37Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 51 ms | 2026-12-20T16:13:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 103 ms | 2026-12-20T16:10:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 57 ms | 2026-12-20T16:14:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 40 ms | 2026-12-20T16:14:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 32 ms | 2026-12-20T16:14:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-20T16:14:48Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2026-12-20T16:14:53Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 903 ms | 2026-12-20T16:12:59Z | HTTP 404 (stream not found) |
| TVC Benin | `VERIFIED_WORKING` | 5 | 200 | 277 ms | 2026-12-20T16:09:44Z | 720p |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 443 ms | 2026-12-20T16:13:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 438 ms | 2026-12-20T16:14:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 438 ms | 2026-12-20T16:14:41Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 462 ms | 2026-12-20T16:13:42Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2026-12-20T16:14:05Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 495 ms | 2026-12-20T16:14:32Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 1005 ms | 2026-12-20T16:14:59Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 621 ms | 2026-12-20T16:14:44Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 1002 ms | 2026-12-20T16:13:19Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-20T16:14:50Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 548 ms | 2026-12-20T16:12:02Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2026-12-20T16:12:03Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 1050 ms | 2026-12-20T16:10:55Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-20T16:09:51Z |  |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 1268 ms | 2026-12-20T16:11:46Z |  |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2026-12-20T16:14:05Z | 720p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2026-12-20T16:13:46Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 479 ms | 2026-12-20T16:13:48Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2026-12-20T16:13:48Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2026-12-20T16:13:51Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 386 ms | 2026-12-20T16:13:51Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2026-12-20T16:13:48Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2026-12-20T16:13:49Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2026-12-20T16:13:41Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 400 ms | 2026-12-20T16:13:52Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 387 ms | 2026-12-20T16:13:52Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 514 ms | 2026-12-20T16:13:33Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 553 ms | 2026-12-20T16:14:25Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 565 ms | 2026-12-20T16:11:54Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 594 ms | 2026-12-20T16:14:13Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 663 ms | 2026-12-20T16:14:35Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `UNKNOWN` | 4 | 200 | 700 ms | 2026-12-20T16:14:44Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 470 ms | 2026-12-20T16:14:51Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 587 ms | 2026-12-20T16:14:59Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 566 ms | 2026-12-20T16:15:02Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 577 ms | 2026-12-20T16:15:05Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 616 ms | 2026-12-20T16:15:08Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2026-12-20T16:11:54Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -2] Name or service not known |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 610 ms | 2026-12-20T16:15:11Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 748 ms | 2026-12-20T16:15:14Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2026-12-20T16:09:58Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 764 ms | 2026-12-20T16:11:31Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 72 ms | 2026-12-20T16:11:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 719 ms | 2026-12-20T16:13:39Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:11:46Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 1532 ms | 2026-12-20T16:12:35Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 703 ms | 2026-12-20T16:11:40Z | 1080p |
| UTV | `TIMEOUT` | 2 | – | – | 2026-12-20T16:10:25Z | no response within 10s |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 501 ms | 2026-12-20T16:10:26Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 682 ms | 2026-12-20T16:14:04Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2026-12-20T16:14:32Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2026-12-20T16:14:46Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 1153 ms | 2026-12-20T16:10:39Z |  |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 1008 ms | 2026-12-20T16:11:36Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 1244 ms | 2026-12-20T16:11:15Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 699 ms | 2026-12-20T16:11:01Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:12:35Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 681 ms | 2026-12-20T16:11:41Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 1096 ms | 2026-12-20T16:13:33Z | 720p |
| VSCTV | `UNKNOWN` | 2 | 403 | 38 ms | 2026-12-20T16:13:14Z | HTTP 403 forbidden (could be regional limits or access control) |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 740 ms | 2026-12-20T16:11:55Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 879 ms | 2026-12-20T16:09:59Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 266 ms | 2026-12-20T16:11:02Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2026-12-20T16:13:14Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2026-12-20T16:13:28Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:14Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2026-12-20T16:14:38Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 85 ms | 2026-12-20T16:14:47Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 86 ms | 2026-12-20T16:14:18Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 72 ms | 2026-12-20T16:14:56Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 135 ms | 2026-12-20T16:13:57Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 401 ms | 2026-12-20T16:13:15Z | unsafe URL in manifest: port 3594 not allowed |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 323 ms | 2026-12-20T16:09:29Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 85 ms | 2026-12-20T16:14:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 134 ms | 2026-12-20T16:13:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 86 ms | 2026-12-20T16:14:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 560 ms | 2026-12-20T16:10:21Z | 720p |
| YourTime TV | `INVALID_STREAM` | 3 | 200 | 185 ms | 2026-12-20T16:11:15Z | unexpected content type text/html |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 826 ms | 2026-12-20T16:15:06Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 1127 ms | 2026-12-20T16:15:14Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:13:00Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2026-12-20T16:12:54Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 1073 ms | 2026-12-20T16:11:03Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 1067 ms | 2026-12-20T16:14:08Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 1071 ms | 2026-12-20T16:14:37Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 443 ms | 2026-12-20T16:13:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `GEO_RESTRICTED` | 2 | 403 | 488 ms | 2026-12-20T16:13:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 398 ms | 2026-12-20T16:13:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `UNAVAILABLE` | 2 | – | – | 2026-12-20T16:15:12Z | connection error: ConnectError: All connection attempts failed |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 610 ms | 2026-12-20T16:11:54Z | HTTP 404 (stream not found) |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 1004 ms | 2026-12-20T16:14:51Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2026-12-20T16:11:45Z |  |

## Changes since the previous run

Compared with the run at 2026-12-20T09:31:31Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 3 |
| Newly quarantined | 0 |
| Restored (verified again after quarantine) | 7 |
| Removed from publication | 0 |

Published 671 · verified playlist 572 · quarantined 179 · pending authorization 5 · integrity OK. Details: `reports/changes.md`.

Tiers: official 671 (572 verified) · community 4039 verified / 387 untested · free VOD 9940 items.
