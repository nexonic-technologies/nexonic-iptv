# Verification report

- Run: `run-20270102T004331Z`
- Started: 2027-01-02T00:43:31Z (UTC) · Finished: 2027-01-02T00:51:11Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 873

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 3 |
| `GEO_RESTRICTED` | 71 |
| `INVALID_STREAM` | 14 |
| `TIMEOUT` | 32 |
| `UNAVAILABLE` | 98 |
| `UNKNOWN` | 58 |
| `VERIFIED_WORKING` | 597 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:46:18Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 117 ms | 2027-01-02T00:45:11Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 44 ms | 2027-01-02T00:44:26Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 48 ms | 2027-01-02T00:48:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2027-01-02T00:45:04Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 738 ms | 2027-01-02T00:44:26Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2027-01-02T00:46:29Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 780 ms | 2027-01-02T00:46:59Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2027-01-02T00:48:21Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 459 ms | 2027-01-02T00:48:43Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 664 ms | 2027-01-02T00:48:51Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 409 ms | 2027-01-02T00:48:59Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 690 ms | 2027-01-02T00:49:06Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 146 ms | 2027-01-02T00:49:11Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-02T00:49:17Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 160 ms | 2027-01-02T00:49:23Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 176 ms | 2027-01-02T00:49:28Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 334 ms | 2027-01-02T00:47:24Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 63 ms | 2027-01-02T00:47:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 62 ms | 2027-01-02T00:48:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 84 ms | 2027-01-02T00:48:55Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 717 ms | 2027-01-02T00:47:24Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 68 ms | 2027-01-02T00:48:23Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 342 ms | 2027-01-02T00:47:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-02T00:44:38Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2027-01-02T00:44:38Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2027-01-02T00:46:37Z |  |
| 5 minut tishiny | `VERIFIED_WORKING` | 5 | 200 | 930 ms | 2027-01-02T00:46:18Z | 720p |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 477 ms | 2027-01-02T00:43:56Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 1151 ms | 2027-01-02T00:46:18Z |  |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 52 ms | 2027-01-02T00:44:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2027-01-02T00:45:51Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:43:31Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-02T00:44:51Z |  |
| Abai TV | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2027-01-02T00:47:35Z | 1080p |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-02T00:43:31Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 238 ms | 2027-01-02T00:47:56Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 648 ms | 2027-01-02T00:45:17Z |  |
| ACN TV | `INVALID_STREAM` | 4 | 200 | 103 ms | 2027-01-02T00:44:01Z | segment bytes are not a recognised media container |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 230 ms | 2027-01-02T00:46:53Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:44:59Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 472 ms | 2027-01-02T00:46:55Z |  |
| Afontovo | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:46:19Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 212 ms | 2027-01-02T00:49:29Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2027-01-02T00:49:34Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 553 ms | 2027-01-02T00:45:37Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2027-01-02T00:44:38Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2027-01-02T00:43:31Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 181 ms | 2027-01-02T00:48:26Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2027-01-02T00:48:43Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2027-01-02T00:47:56Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 433 ms | 2027-01-02T00:47:40Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2027-01-02T00:47:39Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2027-01-02T00:47:41Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 501 ms | 2027-01-02T00:46:06Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 538 ms | 2027-01-02T00:44:53Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2027-01-02T00:45:01Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2027-01-02T00:43:31Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2027-01-02T00:44:27Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:48:13Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:43:33Z | connection error: ConnectError: All connection attempts failed |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:47:31Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `VERIFIED_WORKING` | 5 | 200 | 249 ms | 2027-01-02T00:45:58Z | 720p |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 1013 ms | 2027-01-02T00:46:55Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 387 ms | 2027-01-02T00:44:39Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 682 ms | 2027-01-02T00:46:20Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2027-01-02T00:48:15Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 547 ms | 2027-01-02T00:48:36Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2027-01-02T00:48:47Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2027-01-02T00:48:57Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 610 ms | 2027-01-02T00:49:04Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2027-01-02T00:49:08Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2027-01-02T00:49:12Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 584 ms | 2027-01-02T00:49:20Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 656 ms | 2027-01-02T00:49:28Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 1022 ms | 2027-01-02T00:49:36Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2027-01-02T00:49:45Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2027-01-02T00:49:50Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 599 ms | 2027-01-02T00:49:58Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2027-01-02T00:50:06Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 546 ms | 2027-01-02T00:50:14Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2027-01-02T00:50:19Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2027-01-02T00:50:23Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2027-01-02T00:50:27Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2027-01-02T00:50:35Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2027-01-02T00:50:31Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2027-01-02T00:50:39Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2027-01-02T00:50:43Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 504 ms | 2027-01-02T00:50:47Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2027-01-02T00:50:51Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2027-01-02T00:50:55Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 417 ms | 2027-01-02T00:50:59Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 462 ms | 2027-01-02T00:51:03Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2027-01-02T00:51:07Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2027-01-02T00:51:11Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:45:14Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:47:24Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-02T00:44:17Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 745 ms | 2027-01-02T00:45:16Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2027-01-02T00:47:35Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 316 ms | 2027-01-02T00:47:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 400 ms | 2027-01-02T00:48:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:46:30Z | no response within 10s |
| Asharq News | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2027-01-02T00:46:30Z | 1080p |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:45:34Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `VERIFIED_WORKING` | 5 | 200 | 731 ms | 2027-01-02T00:46:21Z | 1080p |
| Astrahan.Ru TV | `VERIFIED_WORKING` | 5 | 200 | 731 ms | 2027-01-02T00:48:14Z | 1080p |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-02T00:46:48Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 435 ms | 2027-01-02T00:44:27Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2027-01-02T00:47:00Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2027-01-02T00:46:02Z | 320p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 842 ms | 2027-01-02T00:47:43Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 839 ms | 2027-01-02T00:48:25Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:44:46Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2027-01-02T00:48:05Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 44 ms | 2027-01-02T00:44:13Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2027-01-02T00:45:06Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2027-01-02T00:45:06Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2027-01-02T00:47:00Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2027-01-02T00:43:50Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 1181 ms | 2027-01-02T00:44:02Z |  |
| Bailen TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:44:28Z | no response within 10s |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 337 ms | 2027-01-02T00:43:37Z | 1080p |
| Balabol | `VERIFIED_WORKING` | 5 | 200 | 745 ms | 2027-01-02T00:48:13Z | 720p |
| Balapan | `VERIFIED_WORKING` | 5 | 200 | 609 ms | 2027-01-02T00:47:35Z | 1080p |
| Balastan | `VERIFIED_WORKING` | 5 | 200 | 967 ms | 2027-01-02T00:45:12Z |  |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 544 ms | 2027-01-02T00:43:39Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 796 ms | 2027-01-02T00:46:09Z |  |
| BATV Government TV | `UNKNOWN` | 2 | 403 | 46 ms | 2027-01-02T00:48:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| BATV | `UNKNOWN` | 2 | 403 | 44 ms | 2027-01-02T00:47:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 417 ms | 2027-01-02T00:46:54Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2027-01-02T00:45:52Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2027-01-02T00:43:41Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2027-01-02T00:46:02Z | 450p |
| BIG Civic Channel | `UNKNOWN` | 2 | 403 | 58 ms | 2027-01-02T00:47:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 701 ms | 2027-01-02T00:47:09Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 634 ms | 2027-01-02T00:48:22Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `INVALID_STREAM` | 3 | 200 | 270 ms | 2027-01-02T00:44:50Z | unexpected content type text/html |
| Biznet Kids | `INVALID_STREAM` | 3 | 200 | 189 ms | 2027-01-02T00:48:03Z | unexpected content type text/html |
| Biznet Lifestyle | `INVALID_STREAM` | 3 | 200 | 216 ms | 2027-01-02T00:48:30Z | unexpected content type text/html |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2027-01-02T00:46:48Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 109 ms | 2027-01-02T00:47:00Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2027-01-02T00:47:53Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1253 ms | 2027-01-02T00:47:11Z |  |
| Bonce TV | `UNAVAILABLE` | 2 | 404 | 83 ms | 2027-01-02T00:44:14Z | HTTP 404 (stream not found) |
| Botflix Kids | `VERIFIED_WORKING` | 5 | 200 | 373 ms | 2027-01-02T00:49:10Z | 480p |
| Botflix News Network | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2027-01-02T00:49:04Z | 480p |
| Botflix Radioo | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2027-01-02T00:48:28Z | 1080p |
| Botflix TV | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2027-01-02T00:47:56Z | 1080p |
| BR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 394 ms | 2027-01-02T00:47:59Z | 1080p |
| BR Fernsehen Süd | `VERIFIED_WORKING` | 5 | 200 | 309 ms | 2027-01-02T00:48:32Z | 1080p |
| BTB Info | `TIMEOUT` | 2 | – | – | 2027-01-02T00:46:02Z | no response within 10s |
| BTB | `INVALID_STREAM` | 3 | 200 | 451 ms | 2027-01-02T00:46:02Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 205 ms | 2027-01-02T00:44:13Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:43:56Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 580 ms | 2027-01-02T00:44:28Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 502 ms | 2027-01-02T00:45:38Z | 720p |
| BX Arts | `UNKNOWN` | 2 | 403 | 32 ms | 2027-01-02T00:48:25Z | HTTP 403 forbidden (could be regional limits or access control) |
| BX Culture | `UNKNOWN` | 2 | 403 | 42 ms | 2027-01-02T00:47:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 852 ms | 2027-01-02T00:47:09Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 76 ms | 2027-01-02T00:45:50Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 47 ms | 2027-01-02T00:49:06Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2027-01-02T00:43:34Z |  |
| Canal 32 | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T00:44:40Z | 1080p |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 198 ms | 2027-01-02T00:46:07Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 107 ms | 2027-01-02T00:44:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2027-01-02T00:44:29Z |  |
| Canal Cvision | `INVALID_STREAM` | 3 | 200 | 294 ms | 2027-01-02T00:45:50Z | unexpected content type text/html |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 172 ms | 2027-01-02T00:44:23Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:44:14Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-02T00:43:47Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-02T00:47:09Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2027-01-02T00:45:46Z | no response within 10s |
| Canal Once | `VERIFIED_WORKING` | 5 | 200 | 65 ms | 2027-01-02T00:47:37Z | 1080p |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2027-01-02T00:44:29Z | 360p |
| Canal Pulpo TV | `UNKNOWN` | 2 | 403 | 195 ms | 2027-01-02T00:43:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2027-01-02T00:43:47Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:45:11Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2027-01-02T00:47:38Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-02T00:47:01Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 90 ms | 2027-01-02T00:47:56Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 157 ms | 2027-01-02T00:47:01Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2027-01-02T00:44:02Z | 600p |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 195 ms | 2027-01-02T00:47:59Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 423 ms | 2027-01-02T00:46:56Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2027-01-02T00:47:58Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2027-01-02T00:44:02Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-02T00:44:03Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2027-01-02T00:44:03Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2027-01-02T00:44:05Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2027-01-02T00:44:05Z |  |
| Chamber TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:47:36Z | no response within 10s |
| Channel 7 | `GEO_RESTRICTED` | 2 | 403 | 46 ms | 2027-01-02T00:46:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 773 ms | 2027-01-02T00:45:01Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 1150 ms | 2027-01-02T00:44:54Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2027-01-02T00:47:55Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 3984 ms | 2027-01-02T00:46:33Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2027-01-02T00:44:05Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 606 ms | 2027-01-02T00:46:40Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:48:05Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 145 ms | 2027-01-02T00:43:46Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 579 ms | 2027-01-02T00:43:47Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNKNOWN` | 2 | 403 | 40 ms | 2027-01-02T00:47:01Z | HTTP 403 forbidden (could be regional limits or access control) |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 531 ms | 2027-01-02T00:43:40Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2027-01-02T00:44:47Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 79 ms | 2027-01-02T00:43:51Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2027-01-02T00:47:57Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 79 ms | 2027-01-02T00:48:25Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 70 ms | 2027-01-02T00:48:43Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 47 ms | 2027-01-02T00:49:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-02T00:44:31Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 578 ms | 2027-01-02T00:47:55Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 54 ms | 2027-01-02T00:47:01Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `GEO_RESTRICTED` | 2 | 403 | 94 ms | 2027-01-02T00:47:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 492 ms | 2027-01-02T00:48:01Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 411 ms | 2027-01-02T00:48:30Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 469 ms | 2027-01-02T00:48:45Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 456 ms | 2027-01-02T00:48:56Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 348 ms | 2027-01-02T00:49:03Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 683 ms | 2027-01-02T00:45:44Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | 503 | 15 ms | 2027-01-02T00:47:14Z | HTTP 503 (server error) |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2027-01-02T00:47:02Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2027-01-02T00:48:20Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2027-01-02T00:48:39Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:43:35Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| CTB Perth Movies Channel | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:43:37Z | connection error: ConnectError: All connection attempts failed |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2027-01-02T00:43:46Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2027-01-02T00:43:41Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2027-01-02T00:46:30Z |  |
| DanceHits80 | `VERIFIED_WORKING` | 5 | 200 | 1012 ms | 2027-01-02T00:46:22Z |  |
| Das Erste | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2027-01-02T00:47:19Z | 1080p |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 366 ms | 2027-01-02T00:44:17Z | 1080p |
| DBS TV | `VERIFIED_WORKING` | 5 | 200 | 83 ms | 2027-01-02T00:45:32Z |  |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 222 ms | 2027-01-02T00:47:02Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 182 ms | 2027-01-02T00:48:19Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 940 ms | 2027-01-02T00:44:50Z |  |
| Detroit Channel 10 | `UNKNOWN` | 2 | 403 | 115 ms | 2027-01-02T00:47:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 21 | `UNKNOWN` | 2 | 403 | 139 ms | 2027-01-02T00:48:19Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 22 | `UNKNOWN` | 2 | 403 | 75 ms | 2027-01-02T00:48:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| Detroit Channel 68 | `UNKNOWN` | 2 | 403 | 108 ms | 2027-01-02T00:48:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 706 ms | 2027-01-02T00:43:44Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 69 ms | 2027-01-02T00:48:37Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 75 ms | 2027-01-02T00:48:49Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 1051 ms | 2027-01-02T00:46:33Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 789 ms | 2027-01-02T00:48:15Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 1060 ms | 2027-01-02T00:48:42Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 1086 ms | 2027-01-02T00:48:59Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 1072 ms | 2027-01-02T00:49:09Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 808 ms | 2027-01-02T00:49:18Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 794 ms | 2027-01-02T00:49:27Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 1081 ms | 2027-01-02T00:49:37Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 799 ms | 2027-01-02T00:49:47Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 797 ms | 2027-01-02T00:49:56Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 807 ms | 2027-01-02T00:50:06Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 788 ms | 2027-01-02T00:50:15Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 811 ms | 2027-01-02T00:50:24Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 802 ms | 2027-01-02T00:50:33Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 805 ms | 2027-01-02T00:50:41Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1479 ms | 2027-01-02T00:44:07Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 656 ms | 2027-01-02T00:46:09Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 166 ms | 2027-01-02T00:43:53Z | 1080p |
| DR1 | `GEO_RESTRICTED` | 2 | 403 | 138 ms | 2027-01-02T00:47:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| DT Play | `UNAVAILABLE` | 2 | 404 | 589 ms | 2027-01-02T00:43:46Z | HTTP 404 (stream not found) |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 816 ms | 2027-01-02T00:46:02Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 625 ms | 2027-01-02T00:46:57Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2027-01-02T00:45:45Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2027-01-02T00:47:19Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 39 ms | 2027-01-02T00:47:17Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2027-01-02T00:47:18Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 1204 ms | 2027-01-02T00:45:17Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 1146 ms | 2027-01-02T00:48:06Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 891 ms | 2027-01-02T00:45:17Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 648 ms | 2027-01-02T00:48:06Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 649 ms | 2027-01-02T00:49:10Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2027-01-02T00:48:35Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 655 ms | 2027-01-02T00:49:02Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 942 ms | 2027-01-02T00:48:49Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 800 ms | 2027-01-02T00:45:59Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 350 ms | 2027-01-02T00:46:41Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 523 ms | 2027-01-02T00:46:41Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 88 ms | 2027-01-02T00:48:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 95 ms | 2027-01-02T00:44:23Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 547 ms | 2027-01-02T00:44:32Z | 1080p |
| eldo.TV | `VERIFIED_WORKING` | 5 | 200 | 161 ms | 2027-01-02T00:45:34Z |  |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2027-01-02T00:44:16Z | 360p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 659 ms | 2027-01-02T00:47:13Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 428 ms | 2027-01-02T00:46:35Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 569 ms | 2027-01-02T00:46:09Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 85 ms | 2027-01-02T00:48:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 974 ms | 2027-01-02T00:47:24Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2027-01-02T00:48:23Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 737 ms | 2027-01-02T00:48:00Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 774 ms | 2027-01-02T00:44:25Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 792 ms | 2027-01-02T00:48:31Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 160 ms | 2027-01-02T00:48:33Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-02T00:48:47Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 394 ms | 2027-01-02T00:48:59Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2027-01-02T00:49:20Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2027-01-02T00:49:25Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 369 ms | 2027-01-02T00:49:11Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2027-01-02T00:48:03Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 173 ms | 2027-01-02T00:49:15Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2027-01-02T00:44:40Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2027-01-02T00:49:06Z | 720p |
| Farra Play | `UNAVAILABLE` | 2 | 404 | 125 ms | 2027-01-02T00:46:07Z | HTTP 404 (stream not found) |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2027-01-02T00:43:32Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:44:18Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 166 ms | 2027-01-02T00:47:02Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2027-01-02T00:47:54Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 378 ms | 2027-01-02T00:48:09Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 183 ms | 2027-01-02T00:47:23Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:45:59Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 386 ms | 2027-01-02T00:45:49Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2027-01-02T00:47:02Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 251 ms | 2027-01-02T00:47:03Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 242 ms | 2027-01-02T00:48:50Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 120 ms | 2027-01-02T00:47:24Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 499 ms | 2027-01-02T00:48:40Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 181 ms | 2027-01-02T00:48:23Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 385 ms | 2027-01-02T00:45:58Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2027-01-02T00:43:34Z |  |
| Fun Vision | `VERIFIED_WORKING` | 5 | 200 | 756 ms | 2027-01-02T00:47:12Z | 1080p |
| FX 1 | `TIMEOUT` | 2 | – | – | 2027-01-02T00:45:07Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 377 ms | 2027-01-02T00:45:07Z |  |
| Galaxy TV | `UNAVAILABLE` | 3 | 200 | 425 ms | 2027-01-02T00:45:49Z | variant playlist: HTTP 404 (stream not found) |
| Gi Television | `UNAVAILABLE` | 2 | 530 | 55 ms | 2027-01-02T00:47:23Z | HTTP 530 (server error) |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2027-01-02T00:47:03Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2027-01-02T00:48:22Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2027-01-02T00:48:50Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:46:49Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 737 ms | 2027-01-02T00:44:33Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2027-01-02T00:46:22Z | no response within 10s |
| Govorit Moskva | `VERIFIED_WORKING` | 5 | 206 | 768 ms | 2027-01-02T00:46:22Z | 720p |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 400 ms | 2027-01-02T00:46:41Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 1129 ms | 2027-01-02T00:44:08Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 761 ms | 2027-01-02T00:44:55Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 1038 ms | 2027-01-02T00:44:08Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 395 ms | 2027-01-02T00:47:50Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 856 ms | 2027-01-02T00:43:53Z | 1080p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:44:08Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:43:45Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNKNOWN` | 2 | 403 | 39 ms | 2027-01-02T00:47:54Z | HTTP 403 forbidden (could be regional limits or access control) |
| HKTV | `GEO_RESTRICTED` | 2 | 403 | 32 ms | 2027-01-02T00:47:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 887 ms | 2027-01-02T00:45:18Z | 352p |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 874 ms | 2027-01-02T00:45:18Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1202 ms | 2027-01-02T00:45:19Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:45:20Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 996 ms | 2027-01-02T00:45:22Z | 720p |
| HLDG-DTV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:45:23Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 1159 ms | 2027-01-02T00:45:24Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 1174 ms | 2027-01-02T00:45:25Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 1513 ms | 2027-01-02T00:45:26Z |  |
| HOY TV | `GEO_RESTRICTED` | 2 | 403 | 40 ms | 2027-01-02T00:47:27Z | HTTP 403 for a stream known or hinted to be region-limited |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2027-01-02T00:45:59Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2027-01-02T00:44:33Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 763 ms | 2027-01-02T00:44:08Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 654 ms | 2027-01-02T00:46:10Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-02T00:44:14Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 458 ms | 2027-01-02T00:46:50Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1250 ms | 2027-01-02T00:44:55Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 49 ms | 2027-01-02T00:44:44Z |  |
| ICONE TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:43:45Z | no response within 10s |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:43:37Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2027-01-02T00:46:57Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 527 ms | 2027-01-02T00:46:41Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2027-01-02T00:44:44Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2027-01-02T00:46:11Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 338 ms | 2027-01-02T00:48:13Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 865 ms | 2027-01-02T00:47:31Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 269 ms | 2027-01-02T00:44:56Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 464 ms | 2027-01-02T00:44:33Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 885 ms | 2027-01-02T00:46:11Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 785 ms | 2027-01-02T00:44:44Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2027-01-02T00:46:57Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:48:30Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 714 ms | 2027-01-02T00:46:51Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 831 ms | 2027-01-02T00:46:22Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:48:44Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:48:52Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 585 ms | 2027-01-02T00:43:34Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 715 ms | 2027-01-02T00:48:33Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 844 ms | 2027-01-02T00:44:16Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 1039 ms | 2027-01-02T00:44:08Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 735 ms | 2027-01-02T00:45:52Z |  |
| Jingmen Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 1023 ms | 2027-01-02T00:44:08Z |  |
| Jogja TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:44:50Z | DNS resolution failed for stream.jogjatv.co.id: [Errno -3] Temporary failure in name resol |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 475 ms | 2027-01-02T00:45:08Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 292 ms | 2027-01-02T00:44:14Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 609 ms | 2027-01-02T00:45:12Z |  |
| Kan 11 | `VERIFIED_WORKING` | 5 | 200 | 1693 ms | 2027-01-02T00:47:28Z | 1080p |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:43:40Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 646 ms | 2027-01-02T00:47:50Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2027-01-02T00:45:44Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 572 ms | 2027-01-02T00:46:11Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2027-01-02T00:46:54Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 649 ms | 2027-01-02T00:47:31Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:44:01Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2027-01-02T00:47:20Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 176 ms | 2027-01-02T00:43:47Z |  |
| Kriti TV | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2027-01-02T00:47:25Z | 1080p |
| KTK | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:45:28Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 1219 ms | 2027-01-02T00:45:26Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2027-01-02T00:46:54Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 159 ms | 2027-01-02T00:46:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2027-01-02T00:47:24Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 63 ms | 2027-01-02T00:49:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 42 ms | 2027-01-02T00:48:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 33 ms | 2027-01-02T00:48:43Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 49 ms | 2027-01-02T00:49:05Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 44 ms | 2027-01-02T00:44:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 32 ms | 2027-01-02T00:48:01Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 79 ms | 2027-01-02T00:47:24Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 205 ms | 2027-01-02T00:46:00Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 47 ms | 2027-01-02T00:48:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 120 ms | 2027-01-02T00:47:03Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 1085 ms | 2027-01-02T00:47:10Z | 1080p |
| Larivision TV | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2027-01-02T00:44:24Z |  |
| Laura Dave Media TV | `VERIFIED_WORKING` | 5 | 200 | 916 ms | 2027-01-02T00:44:02Z | 720p |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 76 ms | 2027-01-02T00:47:03Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2027-01-02T00:44:40Z | 720p |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:46:32Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2027-01-02T00:44:44Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 574 ms | 2027-01-02T00:43:56Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 222 ms | 2027-01-02T00:47:04Z | HTTP 404 (stream not found) |
| LIVExLIVE | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2027-01-02T00:47:04Z | 1080p |
| Love TV | `UNAVAILABLE` | 2 | 404 | 679 ms | 2027-01-02T00:48:46Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 244 ms | 2027-01-02T00:45:34Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 171 ms | 2027-01-02T00:48:06Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2027-01-02T00:48:34Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 58 ms | 2027-01-02T00:48:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 196 ms | 2027-01-02T00:48:53Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:45:34Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 557 ms | 2027-01-02T00:47:36Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 491 ms | 2027-01-02T00:44:24Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2027-01-02T00:45:36Z | 720p |
| M-Net HD | `UNAVAILABLE` | 2 | 500 | 515 ms | 2027-01-02T00:45:45Z | HTTP 500 (server error) |
| M-Net Info | `UNAVAILABLE` | 2 | 500 | 517 ms | 2027-01-02T00:48:10Z | HTTP 500 (server error) |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 451 ms | 2027-01-02T00:45:45Z | unexpected content type text/html |
| M-Net Sport | `UNAVAILABLE` | 2 | 500 | 387 ms | 2027-01-02T00:48:38Z | HTTP 500 (server error) |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 389 ms | 2027-01-02T00:45:48Z |  |
| Madaniyat | `VERIFIED_WORKING` | 5 | 200 | 965 ms | 2027-01-02T00:48:06Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 46 ms | 2027-01-02T00:44:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 65 ms | 2027-01-02T00:44:19Z | HTTP 403 forbidden (could be regional limits or access control) |
| Master Chefs Academy TV | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2027-01-02T00:46:58Z |  |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2027-01-02T00:43:40Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 146 ms | 2027-01-02T00:47:09Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 5326 ms | 2027-01-02T00:43:48Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2027-01-02T00:46:33Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 314 ms | 2027-01-02T00:47:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 306 ms | 2027-01-02T00:47:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 315 ms | 2027-01-02T00:47:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 283 ms | 2027-01-02T00:43:34Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 416 ms | 2027-01-02T00:45:07Z |  |
| Metaleitor TV | `UNKNOWN` | 2 | 403 | 141 ms | 2027-01-02T00:47:57Z | HTTP 403 forbidden (could be regional limits or access control) |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 597 ms | 2027-01-02T00:43:54Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2027-01-02T00:46:00Z |  |
| Mir Belogorya | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2027-01-02T00:46:23Z | 1080p |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 1481 ms | 2027-01-02T00:45:46Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 1314 ms | 2027-01-02T00:48:12Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 830 ms | 2027-01-02T00:48:37Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 1264 ms | 2027-01-02T00:48:55Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 426 ms | 2027-01-02T00:46:43Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 596 ms | 2027-01-02T00:45:38Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 464 ms | 2027-01-02T00:48:07Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 901 ms | 2027-01-02T00:45:39Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2027-01-02T00:44:14Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2027-01-02T00:45:37Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 1070 ms | 2027-01-02T00:44:49Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2027-01-02T00:46:35Z |  |
| MSJ TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:45:17Z | no response within 10s |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2027-01-02T00:47:04Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 448 ms | 2027-01-02T00:44:44Z | 1080p |
| Nanduti | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2027-01-02T00:46:08Z |  |
| Nano | `VERIFIED_WORKING` | 5 | 200 | 768 ms | 2027-01-02T00:46:23Z | 576p |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2027-01-02T00:44:37Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2027-01-02T00:48:52Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2027-01-02T00:46:12Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 384 ms | 2027-01-02T00:47:04Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 278 ms | 2027-01-02T00:48:22Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 334 ms | 2027-01-02T00:48:42Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2027-01-02T00:47:05Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2027-01-02T00:44:37Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2027-01-02T00:44:19Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-02T00:47:59Z | 1080p |
| NDR Fernsehen Niedersachsen | `VERIFIED_WORKING` | 5 | 200 | 325 ms | 2027-01-02T00:48:30Z | 1080p |
| NDR Fernsehen Schleswig-Holstein | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2027-01-02T00:48:46Z | 1080p |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 356 ms | 2027-01-02T00:47:30Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2027-01-02T00:47:31Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 865 ms | 2027-01-02T00:47:58Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 842 ms | 2027-01-02T00:44:09Z |  |
| Nevskiy | `VERIFIED_WORKING` | 5 | 200 | 937 ms | 2027-01-02T00:48:37Z | 720p |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2027-01-02T00:43:33Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 801 ms | 2027-01-02T00:45:50Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2027-01-02T00:47:34Z | 720p |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 1067 ms | 2027-01-02T00:44:38Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2027-01-02T00:47:23Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 362 ms | 2027-01-02T00:43:46Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2027-01-02T00:46:15Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 115 ms | 2027-01-02T00:47:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 756 ms | 2027-01-02T00:44:20Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 209 ms | 2027-01-02T00:47:05Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2027-01-02T00:48:21Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2027-01-02T00:48:40Z |  |
| NTK TV | `VERIFIED_WORKING` | 5 | 200 | 750 ms | 2027-01-02T00:46:53Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 38 ms | 2027-01-02T00:46:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 50 ms | 2027-01-02T00:48:35Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 49 ms | 2027-01-02T00:48:15Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 59 ms | 2027-01-02T00:48:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 419 ms | 2027-01-02T00:44:33Z | 1080p |
| Oireachtas TV | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2027-01-02T00:44:51Z | 720p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 455 ms | 2027-01-02T00:44:33Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 768 ms | 2027-01-02T00:44:20Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 474 ms | 2027-01-02T00:44:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 468 ms | 2027-01-02T00:47:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 1070 ms | 2027-01-02T00:44:57Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 455 ms | 2027-01-02T00:46:00Z | 1080p |
| ONE | `GEO_RESTRICTED` | 2 | 403 | 292 ms | 2027-01-02T00:47:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 337 ms | 2027-01-02T00:48:52Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2027-01-02T00:46:52Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 1347 ms | 2027-01-02T00:43:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 585 ms | 2027-01-02T00:43:31Z |  |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 664 ms | 2027-01-02T00:43:31Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 238 ms | 2027-01-02T00:43:56Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 850 ms | 2027-01-02T00:45:26Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 429 ms | 2027-01-02T00:45:08Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 688 ms | 2027-01-02T00:45:31Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 732 ms | 2027-01-02T00:44:42Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2027-01-02T00:47:05Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 207 ms | 2027-01-02T00:43:53Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 773 ms | 2027-01-02T00:46:08Z |  |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 464 ms | 2027-01-02T00:47:59Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2027-01-02T00:44:51Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 79 ms | 2027-01-02T00:48:50Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2027-01-02T00:48:59Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2027-01-02T00:48:22Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2027-01-02T00:48:41Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-02T00:47:06Z | 720p |
| PBS | `VERIFIED_WORKING` | 5 | 200 | 53 ms | 2027-01-02T00:47:06Z | 1080p |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 739 ms | 2027-01-02T00:45:11Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 754 ms | 2027-01-02T00:48:05Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 727 ms | 2027-01-02T00:48:34Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2027-01-02T00:46:52Z | no response within 10s |
| Perviy otdel | `VERIFIED_WORKING` | 5 | 200 | 925 ms | 2027-01-02T00:48:52Z | 720p |
| Pes | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2027-01-02T00:49:04Z | 720p |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 322 ms | 2027-01-02T00:47:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `VERIFIED_WORKING` | 5 | 200 | 382 ms | 2027-01-02T00:48:56Z | 480p |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2027-01-02T00:43:31Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 1013 ms | 2027-01-02T00:44:17Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 1087 ms | 2027-01-02T00:46:43Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 925 ms | 2027-01-02T00:48:16Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 1270 ms | 2027-01-02T00:48:40Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 1103 ms | 2027-01-02T00:48:56Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 944 ms | 2027-01-02T00:49:05Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 920 ms | 2027-01-02T00:49:12Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 917 ms | 2027-01-02T00:49:20Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2027-01-02T00:45:12Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2027-01-02T00:44:57Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2027-01-02T00:45:39Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:45:41Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2027-01-02T00:47:42Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 558 ms | 2027-01-02T00:48:25Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 483 ms | 2027-01-02T00:48:44Z |  |
| Qmusic | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2027-01-02T00:45:52Z | 720p |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2027-01-02T00:45:28Z | no response within 10s |
| QPVN | `UNAVAILABLE` | 3 | 200 | 749 ms | 2027-01-02T00:47:10Z | variant playlist: HTTP 404 (stream not found) |
| QTV Gambia | `UNAVAILABLE` | 2 | 404 | 1260 ms | 2027-01-02T00:44:43Z | HTTP 404 (stream not found) |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2027-01-02T00:46:33Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 46 ms | 2027-01-02T00:48:50Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 702 ms | 2027-01-02T00:45:52Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2027-01-02T00:44:46Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2027-01-02T00:45:11Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 687 ms | 2027-01-02T00:43:56Z | 1080p |
| Radio Ticino Channel | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2027-01-02T00:43:54Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 1479 ms | 2027-01-02T00:45:53Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 1338 ms | 2027-01-02T00:46:02Z | 1080p |
| Radyo Gunes | `VERIFIED_WORKING` | 5 | 200 | 659 ms | 2027-01-02T00:46:44Z |  |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 169 ms | 2027-01-02T00:49:10Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 233 ms | 2027-01-02T00:48:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 263 ms | 2027-01-02T00:45:12Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 233 ms | 2027-01-02T00:45:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 266 ms | 2027-01-02T00:48:52Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 256 ms | 2027-01-02T00:48:05Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 325 ms | 2027-01-02T00:48:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2027-01-02T00:47:32Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 310 ms | 2027-01-02T00:49:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 182 ms | 2027-01-02T00:49:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 161 ms | 2027-01-02T00:49:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 200 ms | 2027-01-02T00:48:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 174 ms | 2027-01-02T00:49:06Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:44:49Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 159 ms | 2027-01-02T00:47:06Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 317 ms | 2027-01-02T00:47:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 307 ms | 2027-01-02T00:47:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `VERIFIED_WORKING` | 5 | 200 | 801 ms | 2027-01-02T00:46:24Z | 576p |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 269 ms | 2027-01-02T00:47:07Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 534 ms | 2027-01-02T00:46:12Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 65 ms | 2027-01-02T00:43:31Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 1014 ms | 2027-01-02T00:47:20Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 912 ms | 2027-01-02T00:44:43Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 37 ms | 2027-01-02T00:48:57Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 693 ms | 2027-01-02T00:49:03Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2027-01-02T00:47:26Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 141 ms | 2027-01-02T00:47:26Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2027-01-02T00:45:36Z | 1080p |
| RTL Tele Letzebuerg | `VERIFIED_WORKING` | 5 | 200 | 143 ms | 2027-01-02T00:45:37Z | 1080p |
| RTL Web Radio TV | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2027-01-02T00:45:37Z | 1080p |
| RTL Zwee | `VERIFIED_WORKING` | 5 | 200 | 164 ms | 2027-01-02T00:48:10Z | 1080p |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 1084 ms | 2027-01-02T00:43:40Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 1103 ms | 2027-01-02T00:43:41Z | 480p |
| RTRS plus | `UNAVAILABLE` | 3 | 200 | 797 ms | 2027-01-02T00:43:38Z | variant playlist: HTTP 404 (stream not found) |
| RTRS TV | `UNAVAILABLE` | 2 | 404 | 488 ms | 2027-01-02T00:43:38Z | HTTP 404 (stream not found) |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2027-01-02T00:45:53Z | 1080p |
| RTV Noord | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2027-01-02T00:47:38Z | 1080p |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 737 ms | 2027-01-02T00:46:15Z |  |
| RTV Utrecht | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-02T00:47:38Z | 1080p |
| RTV Zenica | `VERIFIED_WORKING` | 5 | 200 | 853 ms | 2027-01-02T00:43:39Z |  |
| RU.TV Kids | `UNKNOWN` | 2 | 403 | 477 ms | 2027-01-02T00:46:24Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2027-01-02T00:45:02Z | 1080p |
| S1 | `VERIFIED_WORKING` | 5 | 200 | 833 ms | 2027-01-02T00:48:14Z |  |
| S4C | `GEO_RESTRICTED` | 2 | 403 | 104 ms | 2027-01-02T00:47:53Z | HTTP 403 for a stream known or hinted to be region-limited |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 847 ms | 2027-01-02T00:44:51Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 555 ms | 2027-01-02T00:46:25Z | 1080p |
| Samarra TV | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2027-01-02T00:45:02Z | 576p |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 1247 ms | 2027-01-02T00:47:29Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 1143 ms | 2027-01-02T00:48:24Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2027-01-02T00:43:53Z |  |
| Señal Colombia | `VERIFIED_WORKING` | 5 | 200 | 71 ms | 2027-01-02T00:47:15Z |  |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 385 ms | 2027-01-02T00:47:33Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 884 ms | 2027-01-02T00:46:12Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 328 ms | 2027-01-02T00:43:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 330 ms | 2027-01-02T00:47:08Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:43:31Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 404 ms | 2027-01-02T00:45:02Z | 1080p |
| Shandong TV Life Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:44:13Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shandong TV Qilu Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:47:58Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shchyolkovskoe TV | `VERIFIED_WORKING` | 5 | 200 | 732 ms | 2027-01-02T00:46:26Z | 1080p |
| Shef | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2027-01-02T00:49:10Z | 720p |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 469 ms | 2027-01-02T00:44:46Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2027-01-02T00:43:38Z |  |
| Sigma TV | `UNAVAILABLE` | 2 | 404 | 691 ms | 2027-01-02T00:44:16Z | HTTP 404 (stream not found) |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 953 ms | 2027-01-02T00:46:52Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 916 ms | 2027-01-02T00:47:58Z |  |
| Skoraya pomoshch | `VERIFIED_WORKING` | 5 | 200 | 950 ms | 2027-01-02T00:49:17Z | 720p |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2027-01-02T00:43:31Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2027-01-02T00:43:31Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2027-01-02T00:46:49Z | 720p |
| SNN TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:45:08Z | no response within 10s |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 489 ms | 2027-01-02T00:43:57Z |  |
| SolTV | `UNAVAILABLE` | 2 | 404 | 404 ms | 2027-01-02T00:44:44Z | HTTP 404 (stream not found) |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 269 ms | 2027-01-02T00:49:02Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:46:45Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `UNKNOWN` | 2 | 403 | 51 ms | 2027-01-02T00:47:55Z | HTTP 403 forbidden (could be regional limits or access control) |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 490 ms | 2027-01-02T00:47:25Z |  |
| Stingray Classica | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-02T00:43:54Z | 1080p |
| Stingray DJAZZ | `VERIFIED_WORKING` | 5 | 200 | 92 ms | 2027-01-02T00:47:57Z | 1080p |
| Stingray Everything '80s | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2027-01-02T00:48:28Z | 1080p |
| Stingray Hit List | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2027-01-02T00:48:44Z | 1080p |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2027-01-02T00:48:53Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 162 ms | 2027-01-02T00:49:01Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2027-01-02T00:49:05Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 66 ms | 2027-01-02T00:49:08Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 73 ms | 2027-01-02T00:49:11Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2027-01-02T00:49:14Z | 1080p |
| Stingray The Spa | `VERIFIED_WORKING` | 5 | 200 | 83 ms | 2027-01-02T00:49:18Z | 1080p |
| Stingray Today's K-Pop | `VERIFIED_WORKING` | 5 | 200 | 81 ms | 2027-01-02T00:49:21Z | 1080p |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1669 ms | 2027-01-02T00:46:33Z | 1080p |
| Streekstad Central | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2027-01-02T00:45:55Z |  |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T00:48:29Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 828 ms | 2027-01-02T00:47:57Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 96 ms | 2027-01-02T00:47:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 95 ms | 2027-01-02T00:48:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 82 ms | 2027-01-02T00:48:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2027-01-02T00:43:34Z | 1080p |
| Swamiji TV Australian | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2027-01-02T00:47:57Z | 1080p |
| Swamiji TV European | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2027-01-02T00:48:28Z | 1080p |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 330 ms | 2027-01-02T00:47:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 308 ms | 2027-01-02T00:47:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 85 ms | 2027-01-02T00:49:02Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 723 ms | 2027-01-02T00:43:34Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 342 ms | 2027-01-02T00:47:19Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 256 ms | 2027-01-02T00:45:34Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-02T00:47:09Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 327 ms | 2027-01-02T00:48:05Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2027-01-02T00:48:33Z | 720p |
| TBCN | `UNKNOWN` | 2 | 403 | 38 ms | 2027-01-02T00:47:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 639 ms | 2027-01-02T00:45:27Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 429 ms | 2027-01-02T00:46:16Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2027-01-02T00:48:12Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2027-01-02T00:49:31Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2027-01-02T00:48:46Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2027-01-02T00:49:08Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2027-01-02T00:44:33Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 750 ms | 2027-01-02T00:46:15Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 996 ms | 2027-01-02T00:46:15Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 75 ms | 2027-01-02T00:44:46Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 51 ms | 2027-01-02T00:49:08Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:44:42Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 638 ms | 2027-01-02T00:46:52Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:46:01Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 98 ms | 2027-01-02T00:47:24Z | HTTP 400 |
| TeleMia Extra | `VERIFIED_WORKING` | 5 | 200 | 527 ms | 2027-01-02T00:48:05Z |  |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 519 ms | 2027-01-02T00:45:12Z |  |
| Telemotril | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T00:44:35Z | 1080p |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 843 ms | 2027-01-02T00:45:12Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2027-01-02T00:47:08Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2027-01-02T00:43:39Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2027-01-02T00:46:03Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2027-01-02T00:46:15Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 533 ms | 2027-01-02T00:45:42Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:45:12Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 501 ms | 2027-01-02T00:46:46Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 1881 ms | 2027-01-02T00:47:11Z |  |
| Thai Parliament Television | `UNAVAILABLE` | 2 | 404 | 7770 ms | 2027-01-02T00:46:34Z | HTTP 404 (stream not found) |
| The Indie Beat Television | `VERIFIED_WORKING` | 5 | 200 | 443 ms | 2027-01-02T00:47:08Z | 720p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 86 ms | 2027-01-02T00:48:25Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 681 ms | 2027-01-02T00:44:58Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 892 ms | 2027-01-02T00:44:49Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2027-01-02T00:44:35Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 500 ms | 2027-01-02T00:48:15Z | HTTP 401 (authentication required) |
| TJK TV | `UNAVAILABLE` | 2 | 404 | 6907 ms | 2027-01-02T00:46:46Z | HTTP 404 (stream not found) |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 409 ms | 2027-01-02T00:44:44Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 171 ms | 2027-01-02T00:48:07Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 123 ms | 2027-01-02T00:48:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 954 ms | 2027-01-02T00:46:35Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2027-01-02T00:45:45Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 1166 ms | 2027-01-02T00:48:05Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 629 ms | 2027-01-02T00:46:01Z | 1080p |
| TRT 1 | `VERIFIED_WORKING` | 5 | 200 | 231 ms | 2027-01-02T00:47:48Z | 1440p |
| TRT 2 | `UNKNOWN` | 2 | 403 | 86 ms | 2027-01-02T00:47:51Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Arabi | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2027-01-02T00:47:48Z | 1440p |
| TRT Avaz | `UNAVAILABLE` | 4 | 200 | 186 ms | 2027-01-02T00:47:51Z | segment: HTTP 404 (stream not found) |
| TRT Belgesel | `UNKNOWN` | 2 | 403 | 35 ms | 2027-01-02T00:47:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 264 ms | 2027-01-02T00:47:48Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 698 ms | 2027-01-02T00:47:50Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 586 ms | 2027-01-02T00:47:52Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `VERIFIED_WORKING` | 5 | 200 | 475 ms | 2027-01-02T00:47:52Z | 720p |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2027-01-02T00:47:48Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 625 ms | 2027-01-02T00:47:53Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2027-01-02T00:47:48Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 49 ms | 2027-01-02T00:47:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 357 ms | 2027-01-02T00:47:53Z | 1440p |
| TRT World | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2027-01-02T00:47:48Z | 1440p |
| TSV | `UNKNOWN` | 2 | 403 | 931 ms | 2027-01-02T00:45:42Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 366 ms | 2027-01-02T00:46:47Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2027-01-02T00:44:23Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 770 ms | 2027-01-02T00:47:12Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 51 ms | 2027-01-02T00:45:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:43:50Z | no response within 10s |
| TV Câmara | `TIMEOUT` | 2 | – | – | 2027-01-02T00:47:12Z | no response within 10s |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 684 ms | 2027-01-02T00:44:25Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 659 ms | 2027-01-02T00:43:49Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2027-01-02T00:46:47Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 483 ms | 2027-01-02T00:46:16Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 562 ms | 2027-01-02T00:44:25Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 586 ms | 2027-01-02T00:46:32Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 601 ms | 2027-01-02T00:45:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 814 ms | 2027-01-02T00:46:16Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 640 ms | 2027-01-02T00:46:27Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 199 ms | 2027-01-02T00:45:56Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 2358 ms | 2027-01-02T00:43:57Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 635 ms | 2027-01-02T00:43:40Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 725 ms | 2027-01-02T00:47:12Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:43:34Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 445 ms | 2027-01-02T00:46:29Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2027-01-02T00:47:31Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 86 ms | 2027-01-02T00:47:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 205 ms | 2027-01-02T00:44:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 134 ms | 2027-01-02T00:48:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 76 ms | 2027-01-02T00:48:29Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 82 ms | 2027-01-02T00:48:44Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 121 ms | 2027-01-02T00:48:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2027-01-02T00:48:57Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 835 ms | 2027-01-02T00:46:52Z | HTTP 404 (stream not found) |
| TVC Benin | `UNKNOWN` | 2 | 403 | 47 ms | 2027-01-02T00:43:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 356 ms | 2027-01-02T00:47:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 359 ms | 2027-01-02T00:48:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 355 ms | 2027-01-02T00:48:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 434 ms | 2027-01-02T00:47:37Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2027-01-02T00:48:01Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 324 ms | 2027-01-02T00:48:29Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 897 ms | 2027-01-02T00:49:02Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 319 ms | 2027-01-02T00:48:44Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 1405 ms | 2027-01-02T00:47:14Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2027-01-02T00:48:52Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2027-01-02T00:46:05Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2027-01-02T00:46:05Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 1486 ms | 2027-01-02T00:44:51Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 545 ms | 2027-01-02T00:43:50Z |  |
| TVM Internacional | `VERIFIED_WORKING` | 5 | 200 | 1333 ms | 2027-01-02T00:48:10Z |  |
| TVM | `AUTH_REQUIRED` | 2 | 401 | 549 ms | 2027-01-02T00:45:47Z | HTTP 401 (authentication required) |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 1644 ms | 2027-01-02T00:45:48Z |  |
| TVMnews+ | `UNKNOWN` | 2 | 403 | 561 ms | 2027-01-02T00:45:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVMsport+ | `UNKNOWN` | 2 | 403 | 386 ms | 2027-01-02T00:48:10Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2027-01-02T00:48:01Z | 1440p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2027-01-02T00:47:43Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2027-01-02T00:47:43Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2027-01-02T00:47:44Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 291 ms | 2027-01-02T00:47:45Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 274 ms | 2027-01-02T00:47:45Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 214 ms | 2027-01-02T00:47:44Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2027-01-02T00:47:44Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2027-01-02T00:47:36Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2027-01-02T00:47:46Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 294 ms | 2027-01-02T00:47:46Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 688 ms | 2027-01-02T00:47:27Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 701 ms | 2027-01-02T00:48:23Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 418 ms | 2027-01-02T00:45:57Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 399 ms | 2027-01-02T00:48:10Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 354 ms | 2027-01-02T00:48:34Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `INVALID_STREAM` | 3 | 200 | 511 ms | 2027-01-02T00:48:46Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 363 ms | 2027-01-02T00:48:53Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 826 ms | 2027-01-02T00:49:01Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 348 ms | 2027-01-02T00:49:04Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 421 ms | 2027-01-02T00:49:08Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 34 ms | 2027-01-02T00:49:10Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2027-01-02T00:45:57Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 371 ms | 2027-01-02T00:49:12Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `INVALID_STREAM` | 3 | 200 | 605 ms | 2027-01-02T00:49:15Z | manifest: body does not start with #EXTM3U |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2027-01-02T00:43:59Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 1300 ms | 2027-01-02T00:45:30Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 71 ms | 2027-01-02T00:45:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2027-01-02T00:47:34Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:45:48Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `TIMEOUT` | 2 | – | – | 2027-01-02T00:46:27Z | no response within 10s |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 567 ms | 2027-01-02T00:45:43Z | 1080p |
| UTRK | `VERIFIED_WORKING` | 5 | 200 | 988 ms | 2027-01-02T00:48:35Z |  |
| UTV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:44:25Z | connection error: ConnectError: All connection attempts failed |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2027-01-02T00:44:26Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 449 ms | 2027-01-02T00:48:00Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2027-01-02T00:48:31Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2027-01-02T00:48:47Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 970 ms | 2027-01-02T00:44:37Z |  |
| VH010 Robot Music Television | `VERIFIED_WORKING` | 5 | 200 | 381 ms | 2027-01-02T00:48:45Z | 540p |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 762 ms | 2027-01-02T00:45:37Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 712 ms | 2027-01-02T00:45:09Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 691 ms | 2027-01-02T00:44:58Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:46:29Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 568 ms | 2027-01-02T00:45:43Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 760 ms | 2027-01-02T00:47:26Z | 720p |
| VSCTV | `UNKNOWN` | 2 | 403 | 64 ms | 2027-01-02T00:47:08Z | HTTP 403 forbidden (could be regional limits or access control) |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 814 ms | 2027-01-02T00:45:58Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 594 ms | 2027-01-02T00:44:01Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 879 ms | 2027-01-02T00:44:59Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2027-01-02T00:47:08Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 366 ms | 2027-01-02T00:47:21Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:47:08Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2027-01-02T00:48:37Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 83 ms | 2027-01-02T00:48:47Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 129 ms | 2027-01-02T00:48:17Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 62 ms | 2027-01-02T00:48:56Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 74 ms | 2027-01-02T00:47:53Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 333 ms | 2027-01-02T00:47:09Z | unsafe URL in manifest: port 3594 not allowed |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 262 ms | 2027-01-02T00:43:33Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 71 ms | 2027-01-02T00:48:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 98 ms | 2027-01-02T00:47:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 114 ms | 2027-01-02T00:48:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 465 ms | 2027-01-02T00:44:23Z | 720p |
| YourTime TV | `VERIFIED_WORKING` | 5 | 200 | 475 ms | 2027-01-02T00:45:08Z | 1080p |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2027-01-02T00:49:07Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 220 ms | 2027-01-02T00:49:11Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2027-01-02T00:46:53Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 524 ms | 2027-01-02T00:46:47Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 1053 ms | 2027-01-02T00:44:59Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 1097 ms | 2027-01-02T00:48:05Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 1069 ms | 2027-01-02T00:48:35Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 317 ms | 2027-01-02T00:47:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `GEO_RESTRICTED` | 2 | 403 | 331 ms | 2027-01-02T00:47:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 297 ms | 2027-01-02T00:47:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `VERIFIED_WORKING` | 5 | 200 | 95 ms | 2027-01-02T00:49:24Z | 1080p |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 488 ms | 2027-01-02T00:45:58Z | HTTP 404 (stream not found) |
| ZikaTV | `VERIFIED_WORKING` | 5 | 200 | 955 ms | 2027-01-02T00:44:42Z |  |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 1052 ms | 2027-01-02T00:48:51Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 491 ms | 2027-01-02T00:45:46Z |  |

## Changes since the previous run

Compared with the run at 2027-01-01T19:05:37Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 7 |
| Newly quarantined | 7 |
| Restored (verified again after quarantine) | 0 |
| Removed from publication | 0 |

Published 687 · verified playlist 607 · quarantined 161 · pending authorization 0 · integrity OK. Details: `reports/changes.md`.

Tiers: official 687 (607 verified) · community 5502 verified / 837 untested · free VOD 16167 items.

**Needs attention:**

- 7 channel(s) newly quarantined (failing repeatedly)
