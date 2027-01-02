# Verification report

- Run: `run-20270102T172540Z`
- Started: 2027-01-02T17:25:40Z (UTC) · Finished: 2027-01-02T17:34:51Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 873

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 3 |
| `GEO_RESTRICTED` | 66 |
| `INVALID_STREAM` | 29 |
| `TIMEOUT` | 39 |
| `UNAVAILABLE` | 107 |
| `UNKNOWN` | 37 |
| `VERIFIED_WORKING` | 592 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:28:18Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 90 ms | 2027-01-02T17:27:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 24 ms | 2027-01-02T17:26:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 25 ms | 2027-01-02T17:30:15Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 475 ms | 2027-01-02T17:27:10Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2027-01-02T17:26:34Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2027-01-02T17:28:43Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2027-01-02T17:29:14Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 553 ms | 2027-01-02T17:30:33Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 539 ms | 2027-01-02T17:30:59Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 564 ms | 2027-01-02T17:31:06Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 574 ms | 2027-01-02T17:31:13Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 569 ms | 2027-01-02T17:31:21Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2027-01-02T17:31:27Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 183 ms | 2027-01-02T17:31:33Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2027-01-02T17:31:39Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2027-01-02T17:31:45Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2027-01-02T17:29:38Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 30 ms | 2027-01-02T17:29:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 29 ms | 2027-01-02T17:30:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 30 ms | 2027-01-02T17:31:11Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2027-01-02T17:29:38Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2027-01-02T17:30:39Z | 1080p |
| 3sat | `GEO_RESTRICTED` | 2 | 403 | 469 ms | 2027-01-02T17:29:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 462 ms | 2027-01-02T17:26:46Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 466 ms | 2027-01-02T17:26:46Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 521 ms | 2027-01-02T17:28:51Z |  |
| 5 minut tishiny | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:28:18Z | connection error: ConnectError: All connection attempts failed |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2027-01-02T17:26:06Z | 1080p |
| 86 | `VERIFIED_WORKING` | 5 | 200 | 782 ms | 2027-01-02T17:28:19Z |  |
| 9 la Loma TV | `UNAVAILABLE` | 2 | 404 | 617 ms | 2027-01-02T17:26:34Z | HTTP 404 (stream not found) |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2027-01-02T17:27:53Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:25:40Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2027-01-02T17:26:59Z |  |
| Abai TV | `UNKNOWN` | 4 | 200 | 743 ms | 2027-01-02T17:29:49Z | request budget exhausted |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 551 ms | 2027-01-02T17:25:40Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 252 ms | 2027-01-02T17:30:11Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 654 ms | 2027-01-02T17:27:23Z |  |
| ACN TV | `INVALID_STREAM` | 4 | 200 | 102 ms | 2027-01-02T17:26:12Z | segment bytes are not a recognised media container |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 192 ms | 2027-01-02T17:29:08Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:27:04Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 632 ms | 2027-01-02T17:29:09Z |  |
| Afontovo | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:19Z | no response within 10s |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 473 ms | 2027-01-02T17:31:49Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2027-01-02T17:31:54Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 504 ms | 2027-01-02T17:27:39Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2027-01-02T17:26:46Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 162 ms | 2027-01-02T17:25:40Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2027-01-02T17:30:46Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 166 ms | 2027-01-02T17:31:00Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2027-01-02T17:30:11Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2027-01-02T17:29:54Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2027-01-02T17:29:54Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2027-01-02T17:29:54Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 663 ms | 2027-01-02T17:28:06Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 296 ms | 2027-01-02T17:26:59Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 530 ms | 2027-01-02T17:27:05Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 547 ms | 2027-01-02T17:25:40Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 749 ms | 2027-01-02T17:26:35Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:30:28Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 711 ms | 2027-01-02T17:25:41Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:29:45Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2027-01-02T17:28:00Z | 720p |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 926 ms | 2027-01-02T17:29:09Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 465 ms | 2027-01-02T17:26:46Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 914 ms | 2027-01-02T17:28:20Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 1676 ms | 2027-01-02T17:30:28Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 628 ms | 2027-01-02T17:30:55Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 633 ms | 2027-01-02T17:31:10Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 632 ms | 2027-01-02T17:31:20Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 636 ms | 2027-01-02T17:31:29Z |  |
| ANTENNA Anime | `VERIFIED_WORKING` | 5 | 200 | 633 ms | 2027-01-02T17:31:37Z |  |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 640 ms | 2027-01-02T17:31:46Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2027-01-02T17:31:53Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 653 ms | 2027-01-02T17:32:08Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 582 ms | 2027-01-02T17:32:16Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 642 ms | 2027-01-02T17:32:24Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 659 ms | 2027-01-02T17:32:31Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 919 ms | 2027-01-02T17:32:44Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 638 ms | 2027-01-02T17:32:52Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 648 ms | 2027-01-02T17:33:01Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 527 ms | 2027-01-02T17:33:07Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 640 ms | 2027-01-02T17:33:14Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 644 ms | 2027-01-02T17:33:22Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 648 ms | 2027-01-02T17:33:37Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 641 ms | 2027-01-02T17:33:29Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 1549 ms | 2027-01-02T17:33:43Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 644 ms | 2027-01-02T17:33:51Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 584 ms | 2027-01-02T17:33:59Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 644 ms | 2027-01-02T17:34:07Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2027-01-02T17:34:14Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 1527 ms | 2027-01-02T17:34:23Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 632 ms | 2027-01-02T17:34:33Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2027-01-02T17:34:41Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 622 ms | 2027-01-02T17:34:51Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:27:22Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:29:38Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-02T17:26:25Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 612 ms | 2027-01-02T17:27:22Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 827 ms | 2027-01-02T17:29:48Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 1054 ms | 2027-01-02T17:29:35Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 472 ms | 2027-01-02T17:30:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:44Z | no response within 10s |
| Asharq News | `VERIFIED_WORKING` | 5 | 200 | 477 ms | 2027-01-02T17:28:43Z | 1080p |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:27:34Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:21Z | no response within 10s |
| Astrahan.Ru TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:30:28Z | no response within 10s |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2027-01-02T17:29:02Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2027-01-02T17:26:35Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 221 ms | 2027-01-02T17:29:14Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 219 ms | 2027-01-02T17:28:02Z | 1080p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2027-01-02T17:29:56Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 597 ms | 2027-01-02T17:30:40Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:26:54Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2027-01-02T17:30:19Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 37 ms | 2027-01-02T17:26:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 450 ms | 2027-01-02T17:27:10Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 479 ms | 2027-01-02T17:27:10Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 474 ms | 2027-01-02T17:29:14Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 157 ms | 2027-01-02T17:26:01Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2027-01-02T17:26:13Z |  |
| Bailen TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:26:36Z | connection error: ConnectError: All connection attempts failed |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2027-01-02T17:25:46Z | 1080p |
| Balabol | `VERIFIED_WORKING` | 5 | 200 | 2188 ms | 2027-01-02T17:30:28Z | 720p |
| Balapan | `UNKNOWN` | 4 | 200 | 681 ms | 2027-01-02T17:29:49Z | request budget exhausted |
| Balastan | `VERIFIED_WORKING` | 5 | 200 | 684 ms | 2027-01-02T17:27:21Z |  |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2027-01-02T17:25:49Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 581 ms | 2027-01-02T17:28:08Z |  |
| BATV Government TV | `UNAVAILABLE` | 2 | 503 | 10 ms | 2027-01-02T17:30:38Z | HTTP 503 (server error) |
| BATV | `UNAVAILABLE` | 2 | 503 | 5106 ms | 2027-01-02T17:29:14Z | HTTP 503 (server error) |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 533 ms | 2027-01-02T17:29:08Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2027-01-02T17:27:53Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 667 ms | 2027-01-02T17:25:52Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2027-01-02T17:28:02Z | 450p |
| BIG Civic Channel | `VERIFIED_WORKING` | 5 | 200 | 175 ms | 2027-01-02T17:29:15Z | 1080p |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 691 ms | 2027-01-02T17:29:25Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 673 ms | 2027-01-02T17:30:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `INVALID_STREAM` | 3 | 200 | 183 ms | 2027-01-02T17:26:57Z | unexpected content type text/html |
| Biznet Kids | `INVALID_STREAM` | 3 | 200 | 149 ms | 2027-01-02T17:30:17Z | unexpected content type text/html |
| Biznet Lifestyle | `INVALID_STREAM` | 3 | 200 | 148 ms | 2027-01-02T17:30:47Z | unexpected content type text/html |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 70 ms | 2027-01-02T17:29:03Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 170 ms | 2027-01-02T17:29:15Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2027-01-02T17:30:07Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 1207 ms | 2027-01-02T17:29:27Z |  |
| Bonce TV | `UNAVAILABLE` | 2 | 404 | 175 ms | 2027-01-02T17:26:21Z | HTTP 404 (stream not found) |
| Botflix Kids | `VERIFIED_WORKING` | 5 | 200 | 530 ms | 2027-01-02T17:31:26Z | 480p |
| Botflix News Network | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2027-01-02T17:31:21Z | 480p |
| Botflix Radioo | `VERIFIED_WORKING` | 5 | 200 | 504 ms | 2027-01-02T17:30:46Z | 1080p |
| Botflix TV | `VERIFIED_WORKING` | 5 | 200 | 502 ms | 2027-01-02T17:30:11Z | 1080p |
| BR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-02T17:30:14Z | 1080p |
| BR Fernsehen Süd | `VERIFIED_WORKING` | 5 | 200 | 391 ms | 2027-01-02T17:30:49Z | 1080p |
| BTB Info | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:03Z | no response within 10s |
| BTB | `INVALID_STREAM` | 3 | 200 | 622 ms | 2027-01-02T17:28:03Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 22 ms | 2027-01-02T17:26:20Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:26:07Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 776 ms | 2027-01-02T17:26:36Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 570 ms | 2027-01-02T17:27:40Z | 720p |
| BX Arts | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2027-01-02T17:30:41Z | 720p |
| BX Culture | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2027-01-02T17:30:08Z | 720p |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 558 ms | 2027-01-02T17:29:25Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 124 ms | 2027-01-02T17:27:53Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 24 ms | 2027-01-02T17:31:21Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 620 ms | 2027-01-02T17:25:43Z |  |
| Canal 32 | `VERIFIED_WORKING` | 5 | 200 | 464 ms | 2027-01-02T17:26:47Z | 1080p |
| Canal 5 TV Max | `UNAVAILABLE` | 2 | 404 | 233 ms | 2027-01-02T17:28:07Z | HTTP 404 (stream not found) |
| Canal 51 | `UNKNOWN` | 2 | 403 | 203 ms | 2027-01-02T17:26:52Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 498 ms | 2027-01-02T17:26:37Z |  |
| Canal Cvision | `INVALID_STREAM` | 3 | 200 | 174 ms | 2027-01-02T17:27:53Z | unexpected content type text/html |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2027-01-02T17:26:31Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:26:20Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 1341 ms | 2027-01-02T17:25:57Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2027-01-02T17:29:25Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2027-01-02T17:27:48Z | no response within 10s |
| Canal Once | `VERIFIED_WORKING` | 5 | 200 | 194 ms | 2027-01-02T17:29:51Z | 1080p |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2027-01-02T17:26:37Z | 360p |
| Canal Pulpo TV | `UNKNOWN` | 2 | 403 | 232 ms | 2027-01-02T17:25:43Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 577 ms | 2027-01-02T17:25:58Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:27:16Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2027-01-02T17:29:51Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2027-01-02T17:29:16Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 30 ms | 2027-01-02T17:30:11Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 25 ms | 2027-01-02T17:29:17Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `UNAVAILABLE` | 4 | 200 | 185 ms | 2027-01-02T17:26:14Z | segment: HTTP 404 (stream not found) |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 384 ms | 2027-01-02T17:30:12Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 451 ms | 2027-01-02T17:29:09Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 514 ms | 2027-01-02T17:30:13Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 187 ms | 2027-01-02T17:26:14Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 458 ms | 2027-01-02T17:26:14Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 695 ms | 2027-01-02T17:26:15Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 813 ms | 2027-01-02T17:26:15Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2027-01-02T17:26:17Z |  |
| Chamber TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:29:50Z | connection error: ConnectError: All connection attempts failed |
| Channel 7 | `GEO_RESTRICTED` | 2 | 403 | 25 ms | 2027-01-02T17:28:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 915 ms | 2027-01-02T17:27:05Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 719 ms | 2027-01-02T17:26:59Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2027-01-02T17:30:10Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2027-01-02T17:28:47Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2027-01-02T17:26:17Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 541 ms | 2027-01-02T17:28:54Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:30:20Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 213 ms | 2027-01-02T17:25:56Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 435 ms | 2027-01-02T17:25:58Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `INVALID_STREAM` | 3 | 200 | 116 ms | 2027-01-02T17:29:17Z | manifest: body does not start with #EXTM3U |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 1282 ms | 2027-01-02T17:25:50Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2027-01-02T17:26:54Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2027-01-02T17:26:02Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 29 ms | 2027-01-02T17:30:12Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 148 ms | 2027-01-02T17:30:44Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2027-01-02T17:31:00Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2027-01-02T17:31:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 473 ms | 2027-01-02T17:26:38Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2027-01-02T17:30:10Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 29 ms | 2027-01-02T17:29:17Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2027-01-02T17:30:09Z | 1080p |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 614 ms | 2027-01-02T17:30:16Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 829 ms | 2027-01-02T17:30:47Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 540 ms | 2027-01-02T17:31:02Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 269 ms | 2027-01-02T17:31:11Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 670 ms | 2027-01-02T17:31:20Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 541 ms | 2027-01-02T17:27:46Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | 503 | 8 ms | 2027-01-02T17:29:30Z | HTTP 503 (server error) |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 150 ms | 2027-01-02T17:29:17Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 141 ms | 2027-01-02T17:30:35Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2027-01-02T17:30:58Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:25:45Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| CTB Perth Movies Channel | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:25:46Z | connection error: ConnectError: All connection attempts failed |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2027-01-02T17:25:56Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 504 ms | 2027-01-02T17:25:55Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 623 ms | 2027-01-02T17:28:44Z |  |
| DanceHits80 | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:21Z | no response within 10s |
| Das Erste | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2027-01-02T17:29:33Z | 1080p |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 513 ms | 2027-01-02T17:26:25Z | 1080p |
| DBS TV | `VERIFIED_WORKING` | 5 | 200 | 241 ms | 2027-01-02T17:27:33Z |  |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 354 ms | 2027-01-02T17:29:17Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2027-01-02T17:30:32Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 803 ms | 2027-01-02T17:26:57Z |  |
| Detroit Channel 10 | `VERIFIED_WORKING` | 5 | 200 | 210 ms | 2027-01-02T17:29:17Z | 720p |
| Detroit Channel 21 | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2027-01-02T17:30:35Z | 720p |
| Detroit Channel 22 | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2027-01-02T17:30:55Z | 720p |
| Detroit Channel 68 | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2027-01-02T17:31:04Z | 720p |
| Digital Channel | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2027-01-02T17:25:55Z |  |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 347 ms | 2027-01-02T17:30:54Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 129 ms | 2027-01-02T17:31:03Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 665 ms | 2027-01-02T17:28:47Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 662 ms | 2027-01-02T17:30:30Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 660 ms | 2027-01-02T17:30:57Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 664 ms | 2027-01-02T17:31:11Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 657 ms | 2027-01-02T17:31:20Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 1786 ms | 2027-01-02T17:31:27Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2027-01-02T17:31:36Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 666 ms | 2027-01-02T17:31:45Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 653 ms | 2027-01-02T17:31:52Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 653 ms | 2027-01-02T17:31:59Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 649 ms | 2027-01-02T17:32:08Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 1786 ms | 2027-01-02T17:32:15Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 644 ms | 2027-01-02T17:32:26Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 658 ms | 2027-01-02T17:32:34Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2027-01-02T17:32:41Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 943 ms | 2027-01-02T17:26:17Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 606 ms | 2027-01-02T17:28:09Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2027-01-02T17:26:02Z | 1080p |
| DR1 | `VERIFIED_WORKING` | 5 | 200 | 629 ms | 2027-01-02T17:29:38Z | 1080p |
| DT Play | `VERIFIED_WORKING` | 5 | 200 | 2116 ms | 2027-01-02T17:25:56Z |  |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 722 ms | 2027-01-02T17:28:02Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 766 ms | 2027-01-02T17:29:10Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2027-01-02T17:27:48Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2027-01-02T17:29:33Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2027-01-02T17:29:31Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 532 ms | 2027-01-02T17:29:31Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 596 ms | 2027-01-02T17:27:22Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 730 ms | 2027-01-02T17:30:21Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 582 ms | 2027-01-02T17:27:23Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 578 ms | 2027-01-02T17:30:21Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 568 ms | 2027-01-02T17:31:24Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2027-01-02T17:30:52Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 563 ms | 2027-01-02T17:31:17Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 526 ms | 2027-01-02T17:31:04Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 618 ms | 2027-01-02T17:28:00Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2027-01-02T17:28:55Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 606 ms | 2027-01-02T17:28:55Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 31 ms | 2027-01-02T17:30:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2027-01-02T17:26:31Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 622 ms | 2027-01-02T17:26:38Z | 1080p |
| eldo.TV | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2027-01-02T17:27:36Z |  |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2027-01-02T17:26:23Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2027-01-02T17:29:28Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2027-01-02T17:28:50Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 634 ms | 2027-01-02T17:28:09Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 29 ms | 2027-01-02T17:31:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2027-01-02T17:29:39Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 163 ms | 2027-01-02T17:30:38Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 820 ms | 2027-01-02T17:30:15Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 769 ms | 2027-01-02T17:26:33Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 762 ms | 2027-01-02T17:30:49Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 455 ms | 2027-01-02T17:30:49Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 431 ms | 2027-01-02T17:31:03Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 437 ms | 2027-01-02T17:31:14Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 459 ms | 2027-01-02T17:31:38Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 435 ms | 2027-01-02T17:31:44Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 656 ms | 2027-01-02T17:31:27Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 452 ms | 2027-01-02T17:30:17Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 463 ms | 2027-01-02T17:31:31Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2027-01-02T17:26:48Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 704 ms | 2027-01-02T17:31:21Z | 720p |
| Farra Play | `UNAVAILABLE` | 2 | 404 | 235 ms | 2027-01-02T17:28:07Z | HTTP 404 (stream not found) |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2027-01-02T17:25:41Z | 720p |
| Finest TV | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2027-01-02T17:26:26Z |  |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 161 ms | 2027-01-02T17:29:17Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 138 ms | 2027-01-02T17:30:09Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 534 ms | 2027-01-02T17:30:24Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2027-01-02T17:29:38Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:28:00Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2027-01-02T17:27:52Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2027-01-02T17:29:18Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2027-01-02T17:29:18Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 753 ms | 2027-01-02T17:31:07Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2027-01-02T17:29:39Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2027-01-02T17:30:58Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 635 ms | 2027-01-02T17:30:38Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 579 ms | 2027-01-02T17:27:59Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 544 ms | 2027-01-02T17:25:44Z |  |
| Fun Vision | `VERIFIED_WORKING` | 5 | 200 | 829 ms | 2027-01-02T17:29:27Z | 1080p |
| FX 1 | `TIMEOUT` | 2 | – | – | 2027-01-02T17:27:12Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 475 ms | 2027-01-02T17:27:12Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2027-01-02T17:27:52Z | 720p |
| Gi Television | `UNAVAILABLE` | 2 | 530 | 31 ms | 2027-01-02T17:29:38Z | HTTP 530 (server error) |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2027-01-02T17:29:18Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2027-01-02T17:30:38Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2027-01-02T17:31:06Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:29:05Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 472 ms | 2027-01-02T17:26:40Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:21Z | no response within 10s |
| Govorit Moskva | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:22Z | no response within 10s |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 458 ms | 2027-01-02T17:28:56Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 2644 ms | 2027-01-02T17:26:18Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 804 ms | 2027-01-02T17:26:59Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 764 ms | 2027-01-02T17:26:19Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2027-01-02T17:30:04Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 1200 ms | 2027-01-02T17:26:03Z | 1080p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:26:19Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:25:55Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2027-01-02T17:30:09Z | 1080p |
| HKTV | `INVALID_STREAM` | 3 | 200 | 214 ms | 2027-01-02T17:29:19Z | manifest: body does not start with #EXTM3U |
| HLAJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 759 ms | 2027-01-02T17:27:25Z | 352p |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 748 ms | 2027-01-02T17:27:25Z | 1080p |
| HLCG-DTV | `UNAVAILABLE` | 2 | 404 | 748 ms | 2027-01-02T17:27:25Z | HTTP 404 (stream not found) |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:27:26Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2027-01-02T17:27:27Z | 720p |
| HLDG-DTV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:27:28Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 807 ms | 2027-01-02T17:27:29Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 608 ms | 2027-01-02T17:27:29Z | 720p |
| HLKJ-DTV | `UNAVAILABLE` | 3 | 200 | 683 ms | 2027-01-02T17:27:29Z | variant playlist: HTTP 404 (stream not found) |
| HOY TV | `GEO_RESTRICTED` | 2 | 403 | 25 ms | 2027-01-02T17:29:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 607 ms | 2027-01-02T17:28:00Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 485 ms | 2027-01-02T17:26:40Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 658 ms | 2027-01-02T17:26:19Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 613 ms | 2027-01-02T17:28:10Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2027-01-02T17:26:21Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 553 ms | 2027-01-02T17:29:05Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1165 ms | 2027-01-02T17:27:00Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 137 ms | 2027-01-02T17:26:52Z |  |
| ICONE TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:25:55Z | DNS resolution failed for lecteur.iconetv.bj: [Errno -3] Temporary failure in name resolut |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:25:47Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 487 ms | 2027-01-02T17:29:12Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2027-01-02T17:28:56Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2027-01-02T17:26:52Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 554 ms | 2027-01-02T17:28:10Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2027-01-02T17:30:28Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 763 ms | 2027-01-02T17:29:44Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 337 ms | 2027-01-02T17:27:00Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 584 ms | 2027-01-02T17:26:41Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 702 ms | 2027-01-02T17:28:11Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 896 ms | 2027-01-02T17:26:52Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2027-01-02T17:29:12Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:30:48Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `UNAVAILABLE` | 2 | 404 | 721 ms | 2027-01-02T17:29:06Z | HTTP 404 (stream not found) |
| Istoki | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:23Z | no response within 10s |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:31:00Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:31:07Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 682 ms | 2027-01-02T17:25:43Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 531 ms | 2027-01-02T17:30:51Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2027-01-02T17:26:24Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 1490 ms | 2027-01-02T17:26:19Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 695 ms | 2027-01-02T17:27:53Z |  |
| Jingmen Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 2362 ms | 2027-01-02T17:26:19Z |  |
| Jogja TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:26:57Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 514 ms | 2027-01-02T17:27:15Z | 720p |
| Kalu TV | `UNAVAILABLE` | 2 | 404 | 474 ms | 2027-01-02T17:26:20Z | HTTP 404 (stream not found) |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2027-01-02T17:27:20Z |  |
| Kan 11 | `VERIFIED_WORKING` | 5 | 200 | 1687 ms | 2027-01-02T17:29:43Z | 1080p |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:25:50Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 424 ms | 2027-01-02T17:30:04Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 501 ms | 2027-01-02T17:27:47Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 495 ms | 2027-01-02T17:28:12Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2027-01-02T17:29:08Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 734 ms | 2027-01-02T17:29:44Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:26:13Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2027-01-02T17:29:34Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2027-01-02T17:25:58Z |  |
| Kriti TV | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2027-01-02T17:29:39Z | 1080p |
| KTK | `TIMEOUT` | 2 | – | – | 2027-01-02T17:27:31Z | no response within 10s |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 709 ms | 2027-01-02T17:27:30Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2027-01-02T17:29:08Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 266 ms | 2027-01-02T17:28:57Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 557 ms | 2027-01-02T17:29:39Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 24 ms | 2027-01-02T17:31:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 26 ms | 2027-01-02T17:30:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 28 ms | 2027-01-02T17:31:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 22 ms | 2027-01-02T17:31:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 24 ms | 2027-01-02T17:26:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 24 ms | 2027-01-02T17:30:16Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 66 ms | 2027-01-02T17:29:38Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 167 ms | 2027-01-02T17:28:00Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 52 ms | 2027-01-02T17:30:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 136 ms | 2027-01-02T17:29:19Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 612 ms | 2027-01-02T17:29:26Z | 1080p |
| Larivision TV | `UNAVAILABLE` | 2 | 530 | 43 ms | 2027-01-02T17:26:32Z | HTTP 530 (server error) |
| Laura Dave Media TV | `VERIFIED_WORKING` | 5 | 200 | 462 ms | 2027-01-02T17:26:13Z | 720p |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 144 ms | 2027-01-02T17:29:19Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `VERIFIED_WORKING` | 5 | 200 | 85 ms | 2027-01-02T17:26:48Z | 720p |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:28:46Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 334 ms | 2027-01-02T17:26:52Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2027-01-02T17:26:07Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 154 ms | 2027-01-02T17:29:19Z | HTTP 404 (stream not found) |
| LIVExLIVE | `VERIFIED_WORKING` | 5 | 200 | 110 ms | 2027-01-02T17:29:20Z | 1080p |
| Love TV | `UNAVAILABLE` | 2 | 404 | 558 ms | 2027-01-02T17:31:01Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2027-01-02T17:27:35Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2027-01-02T17:30:23Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 463 ms | 2027-01-02T17:30:52Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2027-01-02T17:31:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2027-01-02T17:31:10Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:27:36Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `VERIFIED_WORKING` | 5 | 200 | 687 ms | 2027-01-02T17:29:50Z | 1080p |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 557 ms | 2027-01-02T17:26:32Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2027-01-02T17:27:36Z | 720p |
| M-Net HD | `INVALID_STREAM` | 3 | 200 | 522 ms | 2027-01-02T17:27:47Z | unexpected content type text/html |
| M-Net Info | `INVALID_STREAM` | 3 | 200 | 520 ms | 2027-01-02T17:30:24Z | unexpected content type text/html |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 377 ms | 2027-01-02T17:27:47Z | unexpected content type text/html |
| M-Net Sport | `INVALID_STREAM` | 3 | 200 | 518 ms | 2027-01-02T17:30:52Z | unexpected content type text/html |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 465 ms | 2027-01-02T17:27:51Z |  |
| Madaniyat | `VERIFIED_WORKING` | 5 | 200 | 677 ms | 2027-01-02T17:30:21Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 35 ms | 2027-01-02T17:26:41Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 65 ms | 2027-01-02T17:26:27Z | HTTP 403 forbidden (could be regional limits or access control) |
| Master Chefs Academy TV | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2027-01-02T17:29:13Z |  |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 464 ms | 2027-01-02T17:25:49Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 229 ms | 2027-01-02T17:29:25Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 176 ms | 2027-01-02T17:25:58Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2027-01-02T17:28:48Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 501 ms | 2027-01-02T17:29:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 477 ms | 2027-01-02T17:29:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 477 ms | 2027-01-02T17:29:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 248 ms | 2027-01-02T17:25:43Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2027-01-02T17:27:13Z |  |
| Metaleitor TV | `VERIFIED_WORKING` | 5 | 200 | 243 ms | 2027-01-02T17:30:11Z |  |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 705 ms | 2027-01-02T17:26:05Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 166 ms | 2027-01-02T17:28:01Z |  |
| Mir Belogorya | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:23Z | no response within 10s |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2027-01-02T17:27:48Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2027-01-02T17:30:25Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2027-01-02T17:30:53Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2027-01-02T17:31:05Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 523 ms | 2027-01-02T17:28:57Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 561 ms | 2027-01-02T17:27:41Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 546 ms | 2027-01-02T17:30:25Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2027-01-02T17:27:42Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 636 ms | 2027-01-02T17:26:21Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 472 ms | 2027-01-02T17:27:39Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 568 ms | 2027-01-02T17:26:54Z |  |
| Mosaique FM | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:51Z | no response within 10s |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 599 ms | 2027-01-02T17:27:22Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 472 ms | 2027-01-02T17:29:20Z |  |
| MTV Guyana | `UNAVAILABLE` | 2 | 404 | 444 ms | 2027-01-02T17:26:52Z | HTTP 404 (stream not found) |
| Nanduti | `VERIFIED_WORKING` | 5 | 200 | 453 ms | 2027-01-02T17:28:08Z |  |
| Nano | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:24Z | no response within 10s |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 750 ms | 2027-01-02T17:26:43Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2027-01-02T17:31:08Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 597 ms | 2027-01-02T17:28:12Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2027-01-02T17:29:20Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 138 ms | 2027-01-02T17:30:37Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 200 ms | 2027-01-02T17:30:58Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 496 ms | 2027-01-02T17:29:21Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 461 ms | 2027-01-02T17:26:46Z |  |
| NDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2027-01-02T17:26:27Z | 1080p |
| NDR Fernsehen Mecklenburg-Vorpommern | `VERIFIED_WORKING` | 5 | 200 | 481 ms | 2027-01-02T17:30:15Z | 1080p |
| NDR Fernsehen Niedersachsen | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2027-01-02T17:30:48Z | 1080p |
| NDR Fernsehen Schleswig-Holstein | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2027-01-02T17:31:03Z | 1080p |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 319 ms | 2027-01-02T17:29:43Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 308 ms | 2027-01-02T17:29:44Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 1266 ms | 2027-01-02T17:30:13Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 521 ms | 2027-01-02T17:26:20Z |  |
| Nevskiy | `VERIFIED_WORKING` | 5 | 200 | 579 ms | 2027-01-02T17:31:01Z | 720p |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 559 ms | 2027-01-02T17:25:41Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 717 ms | 2027-01-02T17:27:52Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 25 ms | 2027-01-02T17:29:47Z | 720p |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 915 ms | 2027-01-02T17:26:46Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 506 ms | 2027-01-02T17:29:37Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 355 ms | 2027-01-02T17:25:57Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 554 ms | 2027-01-02T17:28:15Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 86 ms | 2027-01-02T17:29:54Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 919 ms | 2027-01-02T17:26:27Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 140 ms | 2027-01-02T17:29:21Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2027-01-02T17:30:36Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 191 ms | 2027-01-02T17:30:57Z |  |
| NTK TV | `VERIFIED_WORKING` | 5 | 200 | 684 ms | 2027-01-02T17:29:07Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 37 ms | 2027-01-02T17:28:47Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 41 ms | 2027-01-02T17:30:53Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 39 ms | 2027-01-02T17:30:30Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 37 ms | 2027-01-02T17:31:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 574 ms | 2027-01-02T17:26:41Z | 1080p |
| Oireachtas TV | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2027-01-02T17:26:59Z | 720p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2027-01-02T17:26:41Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 882 ms | 2027-01-02T17:26:28Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 587 ms | 2027-01-02T17:26:30Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 651 ms | 2027-01-02T17:30:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 1253 ms | 2027-01-02T17:27:03Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 241 ms | 2027-01-02T17:28:01Z | 1080p |
| ONE | `GEO_RESTRICTED` | 2 | 403 | 356 ms | 2027-01-02T17:29:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 202 ms | 2027-01-02T17:31:07Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 340 ms | 2027-01-02T17:29:06Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 899 ms | 2027-01-02T17:25:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 532 ms | 2027-01-02T17:25:40Z |  |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 667 ms | 2027-01-02T17:25:40Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2027-01-02T17:26:08Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 1092 ms | 2027-01-02T17:27:30Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 472 ms | 2027-01-02T17:27:14Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 926 ms | 2027-01-02T17:27:33Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 850 ms | 2027-01-02T17:26:50Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2027-01-02T17:29:21Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 224 ms | 2027-01-02T17:26:04Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 614 ms | 2027-01-02T17:28:08Z |  |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2027-01-02T17:30:13Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2027-01-02T17:26:59Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 116 ms | 2027-01-02T17:31:07Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 114 ms | 2027-01-02T17:31:15Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 25 ms | 2027-01-02T17:30:37Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 96 ms | 2027-01-02T17:30:58Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2027-01-02T17:29:21Z | 720p |
| PBS | `VERIFIED_WORKING` | 5 | 200 | 139 ms | 2027-01-02T17:29:21Z | 1080p |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 537 ms | 2027-01-02T17:27:16Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2027-01-02T17:30:21Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 534 ms | 2027-01-02T17:30:52Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2027-01-02T17:29:06Z | no response within 10s |
| Perviy otdel | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:31:15Z | connection error: ConnectError: All connection attempts failed |
| Pes | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:31:26Z | connection error: ConnectError: All connection attempts failed |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 448 ms | 2027-01-02T17:29:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2027-01-02T17:31:14Z | 480p |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 246 ms | 2027-01-02T17:25:40Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 963 ms | 2027-01-02T17:26:24Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 1146 ms | 2027-01-02T17:28:58Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 1179 ms | 2027-01-02T17:30:30Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 1171 ms | 2027-01-02T17:30:56Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 1166 ms | 2027-01-02T17:31:10Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 1157 ms | 2027-01-02T17:31:20Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 1151 ms | 2027-01-02T17:31:27Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 1142 ms | 2027-01-02T17:31:34Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2027-01-02T17:27:20Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2027-01-02T17:27:03Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 532 ms | 2027-01-02T17:27:42Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:27:43Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 677 ms | 2027-01-02T17:29:55Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2027-01-02T17:30:40Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 213 ms | 2027-01-02T17:31:00Z |  |
| Qmusic | `VERIFIED_WORKING` | 5 | 200 | 695 ms | 2027-01-02T17:27:54Z | 720p |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2027-01-02T17:27:32Z | no response within 10s |
| QPVN | `UNAVAILABLE` | 3 | 200 | 754 ms | 2027-01-02T17:29:26Z | variant playlist: HTTP 404 (stream not found) |
| QTV Gambia | `UNAVAILABLE` | 2 | 404 | 741 ms | 2027-01-02T17:26:51Z | HTTP 404 (stream not found) |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2027-01-02T17:28:47Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 23 ms | 2027-01-02T17:31:06Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 586 ms | 2027-01-02T17:27:54Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2027-01-02T17:26:52Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2027-01-02T17:27:17Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 720 ms | 2027-01-02T17:26:08Z | 1080p |
| Radio Ticino Channel | `VERIFIED_WORKING` | 5 | 200 | 485 ms | 2027-01-02T17:26:06Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 684 ms | 2027-01-02T17:27:54Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2027-01-02T17:28:04Z | 1080p |
| Radyo Gunes | `VERIFIED_WORKING` | 5 | 200 | 589 ms | 2027-01-02T17:28:59Z |  |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 255 ms | 2027-01-02T17:31:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 229 ms | 2027-01-02T17:31:01Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 335 ms | 2027-01-02T17:27:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 248 ms | 2027-01-02T17:27:18Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 248 ms | 2027-01-02T17:31:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 292 ms | 2027-01-02T17:30:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 295 ms | 2027-01-02T17:31:14Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 28 ms | 2027-01-02T17:29:45Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 238 ms | 2027-01-02T17:31:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 266 ms | 2027-01-02T17:31:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 261 ms | 2027-01-02T17:31:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 294 ms | 2027-01-02T17:30:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 229 ms | 2027-01-02T17:31:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:26:55Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2027-01-02T17:29:22Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 521 ms | 2027-01-02T17:29:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 459 ms | 2027-01-02T17:29:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:27Z | no response within 10s |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 221 ms | 2027-01-02T17:29:22Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2027-01-02T17:28:12Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 59 ms | 2027-01-02T17:25:40Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 975 ms | 2027-01-02T17:29:35Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 919 ms | 2027-01-02T17:26:51Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 33 ms | 2027-01-02T17:31:12Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 530 ms | 2027-01-02T17:31:19Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 542 ms | 2027-01-02T17:29:41Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 124 ms | 2027-01-02T17:29:42Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 318 ms | 2027-01-02T17:27:37Z | 1080p |
| RTL Tele Letzebuerg | `VERIFIED_WORKING` | 5 | 200 | 188 ms | 2027-01-02T17:27:37Z | 1080p |
| RTL Web Radio TV | `VERIFIED_WORKING` | 5 | 200 | 174 ms | 2027-01-02T17:27:38Z | 1080p |
| RTL Zwee | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2027-01-02T17:30:23Z | 1080p |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2027-01-02T17:25:50Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2027-01-02T17:25:51Z | 480p |
| RTRS plus | `VERIFIED_WORKING` | 5 | 200 | 888 ms | 2027-01-02T17:25:47Z | 720p |
| RTRS TV | `UNAVAILABLE` | 2 | 404 | 503 ms | 2027-01-02T17:25:48Z | HTTP 404 (stream not found) |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 276 ms | 2027-01-02T17:27:56Z | 1080p |
| RTV Noord | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2027-01-02T17:29:52Z | 1080p |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2027-01-02T17:28:16Z |  |
| RTV Utrecht | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2027-01-02T17:29:53Z | 1080p |
| RTV Zenica | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2027-01-02T17:25:48Z |  |
| RU.TV Kids | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:30Z | no response within 10s |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 169 ms | 2027-01-02T17:27:07Z | 1080p |
| S1 | `VERIFIED_WORKING` | 5 | 200 | 783 ms | 2027-01-02T17:30:29Z |  |
| S4C | `UNAVAILABLE` | 3 | 200 | 1268 ms | 2027-01-02T17:30:06Z | variant playlist: HTTP 404 (stream not found) |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 787 ms | 2027-01-02T17:26:58Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 680 ms | 2027-01-02T17:28:36Z | 1080p |
| Samarra TV | `INVALID_STREAM` | 3 | 200 | 647 ms | 2027-01-02T17:27:09Z | unexpected content type text/html |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 1070 ms | 2027-01-02T17:29:43Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 1086 ms | 2027-01-02T17:30:40Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 403 ms | 2027-01-02T17:26:04Z |  |
| Señal Colombia | `VERIFIED_WORKING` | 5 | 200 | 91 ms | 2027-01-02T17:29:30Z |  |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 454 ms | 2027-01-02T17:29:46Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 794 ms | 2027-01-02T17:28:12Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 700 ms | 2027-01-02T17:25:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 308 ms | 2027-01-02T17:29:23Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:25:40Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 502 ms | 2027-01-02T17:27:09Z | 1080p |
| Shandong TV Life Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:26:20Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shandong TV Qilu Channel | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:30:12Z | DNS resolution failed for livealone302.iqilu.com: [Errno -2] Name or service not known |
| Shchyolkovskoe TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:41Z | no response within 10s |
| Shef | `VERIFIED_WORKING` | 5 | 200 | 592 ms | 2027-01-02T17:31:39Z | 720p |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 511 ms | 2027-01-02T17:26:53Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2027-01-02T17:25:47Z |  |
| Sigma TV | `UNAVAILABLE` | 2 | 404 | 844 ms | 2027-01-02T17:26:23Z | HTTP 404 (stream not found) |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 1013 ms | 2027-01-02T17:29:06Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 486 ms | 2027-01-02T17:30:12Z |  |
| Skoraya pomoshch | `VERIFIED_WORKING` | 5 | 200 | 930 ms | 2027-01-02T17:31:48Z | 720p |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 220 ms | 2027-01-02T17:25:40Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2027-01-02T17:25:40Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 205 ms | 2027-01-02T17:29:04Z | 720p |
| SNN TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:27:15Z | no response within 10s |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 458 ms | 2027-01-02T17:26:08Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 467 ms | 2027-01-02T17:26:51Z |  |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2027-01-02T17:31:18Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:29:00Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `VERIFIED_WORKING` | 5 | 200 | 86 ms | 2027-01-02T17:30:10Z |  |
| Star Channel International | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2027-01-02T17:29:40Z |  |
| Stingray Classica | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2027-01-02T17:26:04Z | 1080p |
| Stingray DJAZZ | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2027-01-02T17:30:12Z | 1080p |
| Stingray Everything '80s | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2027-01-02T17:30:46Z | 1080p |
| Stingray Hit List | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2027-01-02T17:31:00Z | 1080p |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2027-01-02T17:31:09Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2027-01-02T17:31:18Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2027-01-02T17:31:23Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 98 ms | 2027-01-02T17:31:26Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2027-01-02T17:31:29Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 116 ms | 2027-01-02T17:31:33Z | 1080p |
| Stingray The Spa | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2027-01-02T17:31:36Z | 1080p |
| Stingray Today's K-Pop | `VERIFIED_WORKING` | 5 | 200 | 118 ms | 2027-01-02T17:31:40Z | 1080p |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1160 ms | 2027-01-02T17:28:48Z | 1080p |
| Streekstad Central | `VERIFIED_WORKING` | 5 | 200 | 646 ms | 2027-01-02T17:27:56Z |  |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 638 ms | 2027-01-02T17:30:47Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 718 ms | 2027-01-02T17:30:12Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 81 ms | 2027-01-02T17:30:01Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 39 ms | 2027-01-02T17:30:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 76 ms | 2027-01-02T17:30:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `VERIFIED_WORKING` | 5 | 200 | 480 ms | 2027-01-02T17:25:44Z | 1080p |
| Swamiji TV Australian | `VERIFIED_WORKING` | 5 | 200 | 491 ms | 2027-01-02T17:30:11Z | 1080p |
| Swamiji TV European | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2027-01-02T17:30:46Z | 1080p |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 462 ms | 2027-01-02T17:29:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `GEO_RESTRICTED` | 2 | 403 | 471 ms | 2027-01-02T17:29:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 30 ms | 2027-01-02T17:31:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 900 ms | 2027-01-02T17:25:43Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 470 ms | 2027-01-02T17:29:33Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2027-01-02T17:27:34Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 396 ms | 2027-01-02T17:29:25Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2027-01-02T17:30:19Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2027-01-02T17:30:50Z | 720p |
| TBCN | `INVALID_STREAM` | 3 | 200 | 224 ms | 2027-01-02T17:29:23Z | manifest: body does not start with #EXTM3U |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 512 ms | 2027-01-02T17:27:30Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 542 ms | 2027-01-02T17:28:16Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2027-01-02T17:30:28Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2027-01-02T17:31:45Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2027-01-02T17:31:01Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2027-01-02T17:31:24Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 448 ms | 2027-01-02T17:26:42Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2027-01-02T17:28:13Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 600 ms | 2027-01-02T17:28:14Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2027-01-02T17:26:53Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 23 ms | 2027-01-02T17:31:25Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:26:49Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 1005 ms | 2027-01-02T17:29:06Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:28:01Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 25 ms | 2027-01-02T17:29:38Z | HTTP 400 |
| TeleMia Extra | `UNAVAILABLE` | 2 | 404 | 728 ms | 2027-01-02T17:30:21Z | HTTP 404 (stream not found) |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 740 ms | 2027-01-02T17:27:18Z |  |
| Telemotril | `VERIFIED_WORKING` | 5 | 200 | 586 ms | 2027-01-02T17:26:42Z | 1080p |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 947 ms | 2027-01-02T17:27:18Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 231 ms | 2027-01-02T17:29:23Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2027-01-02T17:25:49Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 831 ms | 2027-01-02T17:28:05Z | 1080p |
| Tequila Music TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:28:14Z | no response within 10s |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 641 ms | 2027-01-02T17:27:44Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:27:20Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 564 ms | 2027-01-02T17:29:01Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 871 ms | 2027-01-02T17:29:26Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 1167 ms | 2027-01-02T17:28:48Z | 1080p |
| The Indie Beat Television | `VERIFIED_WORKING` | 5 | 200 | 517 ms | 2027-01-02T17:29:23Z | 720p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2027-01-02T17:30:43Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 825 ms | 2027-01-02T17:27:04Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 500 | 212 ms | 2027-01-02T17:26:57Z | HTTP 500 (server error) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 500 ms | 2027-01-02T17:26:43Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 424 ms | 2027-01-02T17:30:32Z | HTTP 401 (authentication required) |
| TJK TV | `UNAVAILABLE` | 2 | 404 | 6845 ms | 2027-01-02T17:29:01Z | HTTP 404 (stream not found) |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 240 ms | 2027-01-02T17:26:51Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 183 ms | 2027-01-02T17:30:23Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 353 ms | 2027-01-02T17:30:48Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 621 ms | 2027-01-02T17:28:50Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 392 ms | 2027-01-02T17:27:47Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 1036 ms | 2027-01-02T17:30:21Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 473 ms | 2027-01-02T17:28:02Z | 1080p |
| TRT 1 | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2027-01-02T17:30:01Z | 1440p |
| TRT 2 | `UNKNOWN` | 2 | 403 | 82 ms | 2027-01-02T17:30:05Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Arabi | `VERIFIED_WORKING` | 5 | 200 | 598 ms | 2027-01-02T17:30:03Z | 1440p |
| TRT Avaz | `UNAVAILABLE` | 4 | 200 | 833 ms | 2027-01-02T17:30:05Z | segment: HTTP 404 (stream not found) |
| TRT Belgesel | `UNKNOWN` | 2 | 403 | 26 ms | 2027-01-02T17:30:02Z | HTTP 403 forbidden (could be regional limits or access control) |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 235 ms | 2027-01-02T17:30:02Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 1591 ms | 2027-01-02T17:30:03Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 709 ms | 2027-01-02T17:30:05Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2027-01-02T17:30:06Z | 720p |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2027-01-02T17:30:01Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 253 ms | 2027-01-02T17:30:06Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 398 ms | 2027-01-02T17:30:02Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 89 ms | 2027-01-02T17:30:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 457 ms | 2027-01-02T17:30:06Z | 1440p |
| TRT World | `VERIFIED_WORKING` | 5 | 200 | 273 ms | 2027-01-02T17:30:01Z | 1440p |
| TSV | `UNKNOWN` | 2 | 403 | 616 ms | 2027-01-02T17:27:45Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 487 ms | 2027-01-02T17:29:02Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 505 ms | 2027-01-02T17:26:31Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 822 ms | 2027-01-02T17:29:28Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 38 ms | 2027-01-02T17:27:50Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2027-01-02T17:26:00Z | no response within 10s |
| TV Câmara | `VERIFIED_WORKING` | 5 | 200 | 627 ms | 2027-01-02T17:29:28Z | 1080p |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2027-01-02T17:26:32Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2027-01-02T17:25:59Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2027-01-02T17:29:02Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 575 ms | 2027-01-02T17:28:16Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 694 ms | 2027-01-02T17:26:32Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 523 ms | 2027-01-02T17:28:45Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 539 ms | 2027-01-02T17:27:50Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 802 ms | 2027-01-02T17:28:16Z |  |
| TV PRO | `VERIFIED_WORKING` | 5 | 200 | 661 ms | 2027-01-02T17:28:42Z |  |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 202 ms | 2027-01-02T17:27:56Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 867 ms | 2027-01-02T17:26:09Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 810 ms | 2027-01-02T17:25:50Z |  |
| TV UFOP | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:29:28Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:25:44Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 590 ms | 2027-01-02T17:28:43Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 916 ms | 2027-01-02T17:29:45Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 56 ms | 2027-01-02T17:29:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 100 ms | 2027-01-02T17:26:50Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 64 ms | 2027-01-02T17:30:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 153 ms | 2027-01-02T17:30:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 133 ms | 2027-01-02T17:31:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 61 ms | 2027-01-02T17:31:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 1014 ms | 2027-01-02T17:31:12Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 788 ms | 2027-01-02T17:29:07Z | HTTP 404 (stream not found) |
| TVC Benin | `UNKNOWN` | 2 | 403 | 34 ms | 2027-01-02T17:25:55Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 468 ms | 2027-01-02T17:29:51Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 458 ms | 2027-01-02T17:30:40Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 458 ms | 2027-01-02T17:30:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 468 ms | 2027-01-02T17:29:51Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2027-01-02T17:30:17Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 472 ms | 2027-01-02T17:30:50Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 1015 ms | 2027-01-02T17:31:19Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 471 ms | 2027-01-02T17:31:01Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 1093 ms | 2027-01-02T17:29:29Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 475 ms | 2027-01-02T17:31:09Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 552 ms | 2027-01-02T17:28:05Z | 1080p |
| TVK Stella | `VERIFIED_WORKING` | 5 | 200 | 647 ms | 2027-01-02T17:28:06Z |  |
| TVKU | `UNAVAILABLE` | 2 | 404 | 618 ms | 2027-01-02T17:26:58Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 242 ms | 2027-01-02T17:25:59Z |  |
| TVM Internacional | `VERIFIED_WORKING` | 5 | 200 | 1002 ms | 2027-01-02T17:30:27Z |  |
| TVM | `AUTH_REQUIRED` | 2 | 401 | 471 ms | 2027-01-02T17:27:50Z | HTTP 401 (authentication required) |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 971 ms | 2027-01-02T17:27:51Z |  |
| TVMnews+ | `UNKNOWN` | 2 | 403 | 433 ms | 2027-01-02T17:27:50Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVMsport+ | `UNKNOWN` | 2 | 403 | 431 ms | 2027-01-02T17:30:25Z | HTTP 403 forbidden (could be regional limits or access control) |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 560 ms | 2027-01-02T17:30:17Z | 1440p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 407 ms | 2027-01-02T17:29:56Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 237 ms | 2027-01-02T17:29:57Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2027-01-02T17:29:57Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2027-01-02T17:29:59Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2027-01-02T17:30:00Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 329 ms | 2027-01-02T17:29:58Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 421 ms | 2027-01-02T17:29:59Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2027-01-02T17:29:51Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 328 ms | 2027-01-02T17:30:00Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2027-01-02T17:30:01Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 890 ms | 2027-01-02T17:29:43Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2027-01-02T17:30:40Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `INVALID_STREAM` | 3 | 200 | 649 ms | 2027-01-02T17:27:58Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Aletta Jacobszaal | `INVALID_STREAM` | 3 | 200 | 719 ms | 2027-01-02T17:30:27Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Enquetezaal | `INVALID_STREAM` | 3 | 200 | 1189 ms | 2027-01-02T17:30:52Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Groen van Prinstererzaal | `INVALID_STREAM` | 3 | 200 | 1436 ms | 2027-01-02T17:31:03Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Klompezaal | `INVALID_STREAM` | 3 | 200 | 1517 ms | 2027-01-02T17:31:11Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Max van der Stoelzaal | `INVALID_STREAM` | 3 | 200 | 740 ms | 2027-01-02T17:31:19Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Plenaire zaal | `INVALID_STREAM` | 3 | 200 | 702 ms | 2027-01-02T17:31:20Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 985 ms | 2027-01-02T17:31:22Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `INVALID_STREAM` | 3 | 200 | 49 ms | 2027-01-02T17:31:26Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2027-01-02T17:27:59Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `INVALID_STREAM` | 3 | 200 | 597 ms | 2027-01-02T17:31:26Z | manifest: body does not start with #EXTM3U |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 218 ms | 2027-01-02T17:31:29Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2027-01-02T17:26:09Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 866 ms | 2027-01-02T17:27:33Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 63 ms | 2027-01-02T17:27:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 522 ms | 2027-01-02T17:29:46Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:27:50Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 1214 ms | 2027-01-02T17:28:43Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2027-01-02T17:27:45Z | 1080p |
| UTRK | `VERIFIED_WORKING` | 5 | 200 | 675 ms | 2027-01-02T17:30:53Z |  |
| UTV | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:26:32Z | connection error: ConnectError: All connection attempts failed |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2027-01-02T17:26:34Z | 720p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2027-01-02T17:30:15Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2027-01-02T17:30:49Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 510 ms | 2027-01-02T17:31:03Z | 720p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 2010 ms | 2027-01-02T17:26:43Z |  |
| VH010 Robot Music Television | `VERIFIED_WORKING` | 5 | 200 | 508 ms | 2027-01-02T17:31:02Z | 540p |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 654 ms | 2027-01-02T17:27:38Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 764 ms | 2027-01-02T17:27:15Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 809 ms | 2027-01-02T17:27:04Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:28:43Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 645 ms | 2027-01-02T17:27:46Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 848 ms | 2027-01-02T17:29:41Z | 720p |
| VSCTV | `INVALID_STREAM` | 3 | 200 | 217 ms | 2027-01-02T17:29:24Z | manifest: body does not start with #EXTM3U |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2027-01-02T17:28:00Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2027-01-02T17:26:10Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 755 ms | 2027-01-02T17:27:04Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 394 ms | 2027-01-02T17:29:24Z | 1080p |
| WDR Fernsehen | `VERIFIED_WORKING` | 5 | 200 | 478 ms | 2027-01-02T17:29:36Z | 720p |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:29:24Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 87 ms | 2027-01-02T17:30:55Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2027-01-02T17:31:03Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 237 ms | 2027-01-02T17:30:32Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 85 ms | 2027-01-02T17:31:12Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2027-01-02T17:30:08Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 226 ms | 2027-01-02T17:29:24Z | unexpected content type text/html |
| Yerkir Media | `UNAVAILABLE` | 4 | 200 | 181 ms | 2027-01-02T17:25:41Z | segment: HTTP 404 (stream not found) |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 30 ms | 2027-01-02T17:30:58Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 89 ms | 2027-01-02T17:29:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 36 ms | 2027-01-02T17:30:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 539 ms | 2027-01-02T17:26:31Z | 720p |
| YourTime TV | `VERIFIED_WORKING` | 5 | 200 | 586 ms | 2027-01-02T17:27:15Z | 1080p |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2027-01-02T17:31:21Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 142 ms | 2027-01-02T17:31:25Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2027-01-02T17:29:07Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 516 ms | 2027-01-02T17:29:02Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 1165 ms | 2027-01-02T17:27:04Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 1119 ms | 2027-01-02T17:30:19Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 1172 ms | 2027-01-02T17:30:53Z | 1080p |
| ZDF | `GEO_RESTRICTED` | 2 | 403 | 451 ms | 2027-01-02T17:29:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFinfo | `GEO_RESTRICTED` | 2 | 403 | 447 ms | 2027-01-02T17:29:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZDFneo | `GEO_RESTRICTED` | 2 | 403 | 519 ms | 2027-01-02T17:29:36Z | HTTP 403 for a stream known or hinted to be region-limited |
| ZenLIFE by Stingray | `VERIFIED_WORKING` | 5 | 200 | 119 ms | 2027-01-02T17:31:43Z | 1080p |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 506 ms | 2027-01-02T17:27:59Z | HTTP 404 (stream not found) |
| ZikaTV | `VERIFIED_WORKING` | 5 | 200 | 706 ms | 2027-01-02T17:26:50Z |  |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 1126 ms | 2027-01-02T17:31:09Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 359 ms | 2027-01-02T17:27:49Z |  |

## Changes since the previous run

Compared with the run at 2027-01-02T10:32:17Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 8 |
| Newly quarantined | 1 |
| Restored (verified again after quarantine) | 2 |
| Removed from publication | 0 |

Published 683 · verified playlist 619 · quarantined 160 · pending authorization 0 · integrity OK. Details: `reports/changes.md`.

Tiers: official 683 (619 verified) · community 5512 verified / 702 untested · free VOD 16777 items.

**Needs attention:**

- 1 channel(s) newly quarantined (failing repeatedly)
