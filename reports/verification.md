# Verification report

- Run: `run-20261224T102300Z`
- Started: 2026-12-24T10:23:00Z (UTC) · Finished: 2026-12-24T10:32:30Z (UTC)
- Checked from: github-actions (Linux, GitHub-hosted runner)
- Channels checked: 861

Results describe reachability **from the checker's network location at that time** only.

| Status | Count |
|---|---:|
| `AUTH_REQUIRED` | 2 |
| `GEO_RESTRICTED` | 62 |
| `INVALID_STREAM` | 15 |
| `TIMEOUT` | 41 |
| `UNAVAILABLE` | 160 |
| `UNKNOWN` | 44 |
| `VERIFIED_WORKING` | 537 |

| Channel | Status | Level | HTTP | Latency | Checked (UTC) | Note |
|---|---|---:|---:|---:|---|---|
| 15+ Music | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:25:13Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| 20 | `GEO_RESTRICTED` | 2 | 403 | 15 ms | 2026-12-24T10:24:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| 24 Horas Canarias | `UNKNOWN` | 2 | 403 | 8 ms | 2026-12-24T10:23:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| 24 Horas Catalunya | `UNKNOWN` | 2 | 403 | 7 ms | 2026-12-24T10:26:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| 247 Box TV | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2026-12-24T10:24:18Z |  |
| 28 Kanala Tolosa | `VERIFIED_WORKING` | 5 | 200 | 258 ms | 2026-12-24T10:23:46Z |  |
| 3.16 Channel | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-24T10:25:36Z |  |
| 30A Georgia Hollywood Review | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-24T10:25:58Z | 720p |
| 30A Investment Pitch | `VERIFIED_WORKING` | 5 | 200 | 346 ms | 2026-12-24T10:26:59Z | 720p |
| 30A Lionel Nation | `UNAVAILABLE` | 4 | 200 | 368 ms | 2026-12-24T10:27:16Z | segment: HTTP 404 (stream not found) |
| 30A Loomered TV | `UNAVAILABLE` | 4 | 200 | 374 ms | 2026-12-24T10:27:22Z | segment: HTTP 404 (stream not found) |
| 30A Luxe Life Discovered | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-24T10:27:27Z | 720p |
| 30A Ridiculous TV | `VERIFIED_WORKING` | 5 | 200 | 322 ms | 2026-12-24T10:27:33Z |  |
| 30A Sidewalks | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-24T10:27:37Z | 720p |
| 30A Television Channel | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-24T10:27:41Z | 720p |
| 30A TV Classic Movies | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-24T10:27:45Z | 720p |
| 30A We Love Cars | `VERIFIED_WORKING` | 5 | 200 | 102 ms | 2026-12-24T10:27:49Z | 720p |
| 3Cat Cameres del temps | `VERIFIED_WORKING` | 5 | 200 | 10 ms | 2026-12-24T10:26:20Z | 1080p |
| 3Cat Exclusiu 1 | `GEO_RESTRICTED` | 2 | 403 | 362 ms | 2026-12-24T10:26:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 2 | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-24T10:27:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Exclusiu 3 | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-24T10:27:26Z | HTTP 403 for a stream known or hinted to be region-limited |
| 3Cat Plats bruts | `VERIFIED_WORKING` | 5 | 200 | 151 ms | 2026-12-24T10:26:20Z | 1080p |
| 3CatInfo | `VERIFIED_WORKING` | 5 | 200 | 10 ms | 2026-12-24T10:27:04Z | 1080p |
| 3sat | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:18Z | connection error: ConnectError: All connection attempts failed |
| 4 Music | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2026-12-24T10:23:55Z |  |
| 4Kurd | `VERIFIED_WORKING` | 5 | 200 | 268 ms | 2026-12-24T10:23:56Z |  |
| 4U TV | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2026-12-24T10:25:44Z |  |
| 5 minut tishiny | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:13Z | connection error: ConnectError: All connection attempts failed |
| 7 Info | `VERIFIED_WORKING` | 5 | 200 | 258 ms | 2026-12-24T10:23:20Z | 1080p |
| 86 | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:13Z | no response within 10s |
| 9 la Loma TV | `GEO_RESTRICTED` | 2 | 403 | 34 ms | 2026-12-24T10:23:46Z | HTTP 403 for a stream known or hinted to be region-limited |
| A1 TV | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2026-12-24T10:24:54Z |  |
| A2 CNN | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:00Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aaj Tak | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2026-12-24T10:24:06Z |  |
| Abai TV | `UNKNOWN` | 4 | 200 | 524 ms | 2026-12-24T10:26:29Z | request budget exhausted |
| ABC News (Australia) | `VERIFIED_WORKING` | 5 | 200 | 16 ms | 2026-12-24T10:23:00Z | 720p |
| ABC News Live | `UNAVAILABLE` | 3 | 200 | 40 ms | 2026-12-24T10:26:43Z | variant playlist: HTTP 404 (stream not found) |
| ABN | `VERIFIED_WORKING` | 5 | 200 | 893 ms | 2026-12-24T10:24:27Z |  |
| ACN TV | `VERIFIED_WORKING` | 5 | 200 | 160 ms | 2026-12-24T10:23:26Z |  |
| ACW UG TV | `INVALID_STREAM` | 3 | 200 | 213 ms | 2026-12-24T10:25:54Z | unexpected content type text/html |
| Afaq TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:24:13Z | no response within 10s |
| Afghanistan International | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2026-12-24T10:25:54Z |  |
| Afontovo | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:14Z | no response within 10s |
| Africanews English | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2026-12-24T10:27:53Z | 720p |
| Africanews Français | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2026-12-24T10:27:57Z | 720p |
| Agro TV Moldova | `VERIFIED_WORKING` | 5 | 200 | 347 ms | 2026-12-24T10:24:44Z | 720p |
| Air Connect TV | `VERIFIED_WORKING` | 5 | 200 | 261 ms | 2026-12-24T10:23:56Z |  |
| Al Arabiya | `VERIFIED_WORKING` | 5 | 200 | 113 ms | 2026-12-24T10:23:00Z | 1080p |
| Al Arabiya Business | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2026-12-24T10:27:07Z | 1080p |
| Al Arabiya Programs | `VERIFIED_WORKING` | 5 | 200 | 135 ms | 2026-12-24T10:27:20Z | 1080p |
| Al Hadath | `VERIFIED_WORKING` | 5 | 200 | 136 ms | 2026-12-24T10:26:44Z | 1080p |
| Al Jazeera Arabic | `VERIFIED_WORKING` | 5 | 200 | 231 ms | 2026-12-24T10:26:33Z | 1080p |
| Al Jazeera English | `VERIFIED_WORKING` | 5 | 200 | 29 ms | 2026-12-24T10:26:32Z | 1080p |
| Al Jazeera Mubasher | `VERIFIED_WORKING` | 5 | 200 | 216 ms | 2026-12-24T10:26:33Z | 1080p |
| Al Najah News | `VERIFIED_WORKING` | 5 | 200 | 471 ms | 2026-12-24T10:25:03Z | 1080p |
| Alankar TV | `VERIFIED_WORKING` | 5 | 200 | 247 ms | 2026-12-24T10:24:06Z | 720p |
| Alawla TV | `VERIFIED_WORKING` | 5 | 200 | 300 ms | 2026-12-24T10:24:13Z | 1080p |
| AlbKanale Music TV | `VERIFIED_WORKING` | 5 | 200 | 383 ms | 2026-12-24T10:23:01Z | 1080p |
| Alcarria TV | `VERIFIED_WORKING` | 5 | 200 | 155 ms | 2026-12-24T10:23:46Z | 576p |
| alpha Cinema | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:26:55Z | DNS resolution failed for live.15plusmg.ru: [Errno -2] Name or service not known |
| AlternaTV | `VERIFIED_WORKING` | 5 | 200 | 488 ms | 2026-12-24T10:23:02Z |  |
| Alþingi | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:26:25Z | DNS resolution failed for althingi-live.secure.footprint.net: [Errno -2] Name or service n |
| America Internacional | `UNAVAILABLE` | 4 | 200 | 56 ms | 2026-12-24T10:24:59Z | connection error: ConnectError |
| Anand TV | `VERIFIED_WORKING` | 5 | 200 | 971 ms | 2026-12-24T10:25:55Z | 720p |
| AnimationVideoPhoto WebTV | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2026-12-24T10:23:56Z | 720p |
| ANTENNA 2000s Movies | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2026-12-24T10:25:14Z |  |
| ANTENNA 70s Movies | `VERIFIED_WORKING` | 5 | 200 | 618 ms | 2026-12-24T10:26:56Z |  |
| ANTENNA 80s Movies | `VERIFIED_WORKING` | 5 | 200 | 720 ms | 2026-12-24T10:27:17Z |  |
| ANTENNA Action Comedy | `VERIFIED_WORKING` | 5 | 200 | 1089 ms | 2026-12-24T10:27:33Z |  |
| ANTENNA Adventure | `VERIFIED_WORKING` | 5 | 200 | 1076 ms | 2026-12-24T10:27:46Z |  |
| ANTENNA Amoral | `VERIFIED_WORKING` | 5 | 200 | 573 ms | 2026-12-24T10:27:54Z |  |
| ANTENNA Anime | `UNAVAILABLE` | 2 | 503 | 314 ms | 2026-12-24T10:27:57Z | HTTP 503 (server error) |
| ANTENNA Cartoons | `VERIFIED_WORKING` | 5 | 200 | 2298 ms | 2026-12-24T10:28:28Z |  |
| ANTENNA China & Hong Kong | `VERIFIED_WORKING` | 5 | 200 | 923 ms | 2026-12-24T10:29:09Z |  |
| ANTENNA Comedy | `VERIFIED_WORKING` | 5 | 200 | 1222 ms | 2026-12-24T10:29:25Z |  |
| ANTENNA Crime | `VERIFIED_WORKING` | 5 | 200 | 2134 ms | 2026-12-24T10:29:39Z |  |
| ANTENNA Detective | `VERIFIED_WORKING` | 5 | 200 | 993 ms | 2026-12-24T10:29:50Z |  |
| ANTENNA Disaster Movies | `VERIFIED_WORKING` | 5 | 200 | 1736 ms | 2026-12-24T10:29:59Z |  |
| ANTENNA Epics & Legends | `VERIFIED_WORKING` | 5 | 200 | 368 ms | 2026-12-24T10:30:08Z |  |
| ANTENNA Family | `VERIFIED_WORKING` | 5 | 200 | 388 ms | 2026-12-24T10:30:34Z |  |
| ANTENNA Fantasy | `VERIFIED_WORKING` | 5 | 200 | 412 ms | 2026-12-24T10:30:44Z |  |
| ANTENNA German Cinema | `VERIFIED_WORKING` | 5 | 200 | 892 ms | 2026-12-24T10:30:55Z |  |
| ANTENNA History Movies | `VERIFIED_WORKING` | 5 | 200 | 443 ms | 2026-12-24T10:31:00Z |  |
| ANTENNA Hollywood Classics | `VERIFIED_WORKING` | 5 | 200 | 1005 ms | 2026-12-24T10:31:09Z |  |
| ANTENNA Horror Comedy | `VERIFIED_WORKING` | 5 | 200 | 714 ms | 2026-12-24T10:31:28Z |  |
| ANTENNA Horror | `VERIFIED_WORKING` | 5 | 200 | 649 ms | 2026-12-24T10:31:20Z |  |
| ANTENNA Kids | `VERIFIED_WORKING` | 5 | 200 | 676 ms | 2026-12-24T10:31:48Z |  |
| ANTENNA Korean Cinema | `VERIFIED_WORKING` | 5 | 200 | 1507 ms | 2026-12-24T10:31:56Z |  |
| ANTENNA Mafia & Gangsters | `VERIFIED_WORKING` | 5 | 200 | 327 ms | 2026-12-24T10:32:09Z |  |
| ANTENNA Martial Arts | `VERIFIED_WORKING` | 5 | 200 | 314 ms | 2026-12-24T10:32:12Z |  |
| ANTENNA Monsters & Zombies | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2026-12-24T10:32:16Z |  |
| ANTENNA New Releases | `VERIFIED_WORKING` | 5 | 200 | 377 ms | 2026-12-24T10:32:19Z |  |
| ANTENNA Noir | `VERIFIED_WORKING` | 5 | 200 | 422 ms | 2026-12-24T10:32:23Z |  |
| ANTENNA War | `VERIFIED_WORKING` | 5 | 200 | 150 ms | 2026-12-24T10:32:27Z |  |
| ANTENNA Westerns | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-24T10:32:30Z |  |
| Apsara TV11 | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:24Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Aragón TV | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:26:21Z | DNS resolution failed for cartv.streaming.aranova.es: [Errno -2] Name or service not known |
| ARD-alpha | `VERIFIED_WORKING` | 5 | 200 | 233 ms | 2026-12-24T10:23:39Z | 1080p |
| ARDB TV | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-24T10:24:25Z |  |
| Arirang TV | `VERIFIED_WORKING` | 5 | 200 | 614 ms | 2026-12-24T10:26:29Z | 1080p |
| ARTE (Deutsch) | `GEO_RESTRICTED` | 2 | 403 | 311 ms | 2026-12-24T10:26:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| ARTE (Français) | `GEO_RESTRICTED` | 2 | 403 | 276 ms | 2026-12-24T10:27:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| Aryen TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:37Z | no response within 10s |
| Asharq News | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:36Z | connection error: ConnectError: All connection attempts failed |
| Asia TV | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:24:41Z | DNS resolution failed for stream.asiatvnet.com: [Errno -2] Name or service not known |
| Astrahan.Ru Sport | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:14Z | no response within 10s |
| Astrahan.Ru TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:26:56Z | no response within 10s |
| Atlantic TV | `VERIFIED_WORKING` | 5 | 200 | 205 ms | 2026-12-24T10:25:49Z |  |
| Atlantico Television | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2026-12-24T10:23:46Z | 1080p |
| Atlas | `VERIFIED_WORKING` | 5 | 200 | 165 ms | 2026-12-24T10:25:58Z | 1080p |
| ATM Rozrywka | `VERIFIED_WORKING` | 5 | 200 | 696 ms | 2026-12-24T10:25:01Z | 1080p |
| Atomic Academy TV | `VERIFIED_WORKING` | 5 | 200 | 390 ms | 2026-12-24T10:26:34Z |  |
| Atomic TV | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2026-12-24T10:27:05Z |  |
| ATV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:24:03Z | no response within 10s |
| ATV Spirit | `TIMEOUT` | 2 | – | – | 2026-12-24T10:26:49Z | no response within 10s |
| Aupur Television | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-24T10:23:33Z | HTTP 403 forbidden (could be regional limits or access control) |
| AVA Family | `VERIFIED_WORKING` | 5 | 200 | 243 ms | 2026-12-24T10:24:19Z | 1080p |
| AVA Series | `VERIFIED_WORKING` | 5 | 200 | 268 ms | 2026-12-24T10:24:19Z |  |
| Avang TV | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2026-12-24T10:25:58Z |  |
| Az Star TV | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2026-12-24T10:23:17Z | 1080p |
| Baicheng TV | `VERIFIED_WORKING` | 5 | 200 | 888 ms | 2026-12-24T10:23:27Z |  |
| Bailen TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:47Z | connection error: ConnectError: All connection attempts failed |
| Baku.TV | `VERIFIED_WORKING` | 5 | 200 | 248 ms | 2026-12-24T10:23:06Z | 1080p |
| Balabol | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:55Z | connection error: ConnectError: All connection attempts failed |
| Balapan | `UNKNOWN` | 4 | 200 | 563 ms | 2026-12-24T10:26:30Z | request budget exhausted |
| BAM-TV | `VERIFIED_WORKING` | 5 | 200 | 286 ms | 2026-12-24T10:23:08Z | 1080p |
| Banat TV | `VERIFIED_WORKING` | 5 | 200 | 377 ms | 2026-12-24T10:25:05Z |  |
| BATV Government TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:59Z | connection error: ConnectError: All connection attempts failed |
| BATV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:59Z | connection error: ConnectError: All connection attempts failed |
| BBS TV | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-24T10:25:54Z |  |
| BEATTV | `VERIFIED_WORKING` | 5 | 200 | 311 ms | 2026-12-24T10:24:54Z |  |
| Benin Web TV | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2026-12-24T10:23:09Z |  |
| Bialogardzka Telewizja Kablowa | `VERIFIED_WORKING` | 5 | 200 | 410 ms | 2026-12-24T10:25:01Z | 450p |
| BIG Civic Channel | `VERIFIED_WORKING` | 5 | 200 | 151 ms | 2026-12-24T10:25:59Z | 1080p |
| BIZ Cinema | `UNKNOWN` | 2 | 403 | 512 ms | 2026-12-24T10:26:07Z | HTTP 403 forbidden (could be regional limits or access control) |
| BIZ TV | `UNKNOWN` | 2 | 403 | 499 ms | 2026-12-24T10:27:03Z | HTTP 403 forbidden (could be regional limits or access control) |
| Biznet Adventure | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:24:04Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Kids | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:26:49Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Biznet Lifestyle | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:27:09Z | DNS resolution failed for livestream.biznetvideo.net: [Errno -2] Name or service not known |
| Bizz TV | `VERIFIED_WORKING` | 5 | 200 | 198 ms | 2026-12-24T10:25:50Z | 1080p |
| Bloomberg Originals | `VERIFIED_WORKING` | 5 | 200 | 28 ms | 2026-12-24T10:26:00Z | 1080p |
| Bloomberg Television | `VERIFIED_WORKING` | 5 | 200 | 32 ms | 2026-12-24T10:26:41Z | 720p |
| BOKTV | `VERIFIED_WORKING` | 5 | 200 | 972 ms | 2026-12-24T10:26:08Z |  |
| Bonce TV | `VERIFIED_WORKING` | 5 | 200 | 83 ms | 2026-12-24T10:23:37Z | 480p |
| Botflix News Network | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:01Z | connection error: ConnectError: All connection attempts failed |
| Botflix Radioo | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:59Z | connection error: ConnectError: All connection attempts failed |
| Botflix TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:14Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:46Z | connection error: ConnectError: All connection attempts failed |
| BR Fernsehen Süd | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:08Z | connection error: ConnectError: All connection attempts failed |
| BTB Info | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:01Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| BTB | `INVALID_STREAM` | 3 | 200 | 352 ms | 2026-12-24T10:25:01Z | manifest: body does not start with #EXTM3U |
| Buenisima Radio TV | `VERIFIED_WORKING` | 5 | 200 | 229 ms | 2026-12-24T10:23:33Z |  |
| Buin Somos Todos | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:23:20Z | DNS resolution failed for bst.buin.cl: [Errno -5] No address associated with hostname |
| BurrianaTeVe | `VERIFIED_WORKING` | 5 | 200 | 203 ms | 2026-12-24T10:23:47Z | 1080p |
| Busuioc TV | `VERIFIED_WORKING` | 5 | 200 | 349 ms | 2026-12-24T10:24:44Z | 720p |
| BX Arts | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:05Z | connection error: ConnectError: All connection attempts failed |
| BX Culture | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:41Z | connection error: ConnectError: All connection attempts failed |
| Can Tho TV | `VERIFIED_WORKING` | 5 | 200 | 748 ms | 2026-12-24T10:26:08Z |  |
| Canal 10 | `INVALID_STREAM` | 3 | 200 | 35 ms | 2026-12-24T10:24:53Z | unexpected content type text/html |
| Canal 24 Horas | `UNKNOWN` | 2 | 403 | 9 ms | 2026-12-24T10:27:36Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 3 Arroyito | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2026-12-24T10:23:02Z |  |
| Canal 5 TV Max | `VERIFIED_WORKING` | 5 | 200 | 64 ms | 2026-12-24T10:25:03Z |  |
| Canal 51 | `UNKNOWN` | 2 | 403 | 49 ms | 2026-12-24T10:24:00Z | HTTP 403 forbidden (could be regional limits or access control) |
| Canal 56 Castellon | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-24T10:23:48Z |  |
| Canal Cvision | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:24:54Z | DNS resolution failed for stream.cvision.live: [Errno -2] Name or service not known |
| Canal del Sol | `VERIFIED_WORKING` | 5 | 200 | 97 ms | 2026-12-24T10:23:43Z |  |
| Canal Dos | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:23:33Z | DNS resolution failed for stream2.micanal2.tv: [Errno -2] Name or service not known |
| Canal Gov | `VERIFIED_WORKING` | 5 | 200 | 529 ms | 2026-12-24T10:23:14Z | 720p |
| Canal I | `VERIFIED_WORKING` | 5 | 200 | 81 ms | 2026-12-24T10:26:07Z | 1080p |
| Canal Macau | `TIMEOUT` | 2 | – | – | 2026-12-24T10:24:51Z | no response within 10s |
| Canal Once | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:32Z | connection error: ConnectError: All connection attempts failed |
| Canal Parlamento | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-24T10:23:49Z | 360p |
| Canal Pulpo TV | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2026-12-24T10:23:02Z |  |
| Canal UOL | `VERIFIED_WORKING` | 5 | 200 | 361 ms | 2026-12-24T10:23:14Z | 1080p |
| Canale 5 | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:24:23Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Capital 21 | `TIMEOUT` | 2 | – | – | 2026-12-24T10:26:32Z | no response within 10s |
| Cartoon Cartoons | `VERIFIED_WORKING` | 5 | 200 | 207 ms | 2026-12-24T10:26:01Z | 1080p |
| CBS News 24/7 | `UNAVAILABLE` | 2 | 400 | 11 ms | 2026-12-24T10:26:44Z | HTTP 400 |
| CBS News Detroit | `UNAVAILABLE` | 3 | 200 | 46 ms | 2026-12-24T10:26:01Z | variant playlist: HTTP 404 (stream not found) |
| CCTV+ 1 | `UNAVAILABLE` | 4 | 200 | 269 ms | 2026-12-24T10:23:28Z | segment: HTTP 404 (stream not found) |
| CCTV+ 2 | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2026-12-24T10:26:45Z | 600p |
| Celeb TV UK | `VERIFIED_WORKING` | 5 | 200 | 252 ms | 2026-12-24T10:25:55Z |  |
| CGTN | `VERIFIED_WORKING` | 5 | 200 | 121 ms | 2026-12-24T10:26:45Z | 1080p |
| CGTN Arabic | `VERIFIED_WORKING` | 5 | 200 | 257 ms | 2026-12-24T10:23:28Z |  |
| CGTN Documentary | `VERIFIED_WORKING` | 5 | 200 | 540 ms | 2026-12-24T10:23:29Z | 1080p |
| CGTN French | `VERIFIED_WORKING` | 5 | 200 | 472 ms | 2026-12-24T10:23:29Z |  |
| CGTN Russian | `VERIFIED_WORKING` | 5 | 200 | 246 ms | 2026-12-24T10:23:30Z |  |
| CGTN Spanish | `VERIFIED_WORKING` | 5 | 200 | 24 ms | 2026-12-24T10:23:30Z |  |
| Chamber TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:30Z | connection error: ConnectError: All connection attempts failed |
| Channel 7 | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:37Z | connection error: ConnectError: All connection attempts failed |
| Channel8 | `VERIFIED_WORKING` | 5 | 200 | 625 ms | 2026-12-24T10:24:14Z | 1080p |
| Chardikla Time TV | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2026-12-24T10:24:06Z | 1080p |
| CHARGE! | `VERIFIED_WORKING` | 5 | 200 | 50 ms | 2026-12-24T10:26:43Z | 1080p |
| Charoen Cable 37 TV | `VERIFIED_WORKING` | 5 | 200 | 592 ms | 2026-12-24T10:25:39Z | 1080p |
| China Weather Channel | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:31Z | no response within 10s |
| Cine 1 | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2026-12-24T10:25:44Z | 1080p |
| Cine34 | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:26:49Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Cinerama Television | `UNAVAILABLE` | 2 | 404 | 75 ms | 2026-12-24T10:23:13Z | HTTP 404 (stream not found) |
| Cinturao Verde | `INVALID_STREAM` | 3 | 200 | 318 ms | 2026-12-24T10:23:14Z | manifest: body does not start with #EXTM3U |
| City of Loveland TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:01Z | connection error: ConnectError: All connection attempts failed |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 548 ms | 2026-12-24T10:23:08Z | 1080p |
| City TV | `VERIFIED_WORKING` | 5 | 200 | 325 ms | 2026-12-24T10:24:03Z |  |
| CityNews Calgary | `VERIFIED_WORKING` | 5 | 200 | 42 ms | 2026-12-24T10:23:17Z | 720p |
| CityNews Edmonton | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2026-12-24T10:26:44Z |  |
| CityNews Toronto | `VERIFIED_WORKING` | 5 | 200 | 36 ms | 2026-12-24T10:27:06Z | 720p |
| CityNews Vancouver | `VERIFIED_WORKING` | 5 | 200 | 54 ms | 2026-12-24T10:27:19Z | 720p |
| Clan | `GEO_RESTRICTED` | 2 | 403 | 16 ms | 2026-12-24T10:27:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| Clan Internacional | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-24T10:23:50Z |  |
| Classic Arts Showcase | `VERIFIED_WORKING` | 5 | 200 | 337 ms | 2026-12-24T10:26:43Z | 720p |
| Cloudflare TV | `UNKNOWN` | 2 | 403 | 27 ms | 2026-12-24T10:26:01Z | HTTP 403 forbidden (could be regional limits or access control) |
| CMAC 2 | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2026-12-24T10:26:42Z | 1080p |
| Congreso de los Diputados 1 | `UNAVAILABLE` | 3 | 200 | 105 ms | 2026-12-24T10:26:46Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 2 | `UNAVAILABLE` | 3 | 200 | 345 ms | 2026-12-24T10:27:09Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 3 | `UNAVAILABLE` | 3 | 200 | 346 ms | 2026-12-24T10:27:20Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 4 | `UNAVAILABLE` | 3 | 200 | 350 ms | 2026-12-24T10:27:27Z | variant playlist: HTTP 404 (stream not found) |
| Congreso de los Diputados 5 | `UNAVAILABLE` | 3 | 200 | 317 ms | 2026-12-24T10:27:33Z | variant playlist: HTTP 404 (stream not found) |
| Cool TV | `UNAVAILABLE` | 2 | 404 | 325 ms | 2026-12-24T10:24:49Z | HTTP 404 (stream not found) |
| CPAC (English) | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:14Z | connection error: ConnectError: All connection attempts failed |
| CT-N Court Feed | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2026-12-24T10:26:01Z | 360p |
| CT-N Live Stream 2 | `VERIFIED_WORKING` | 5 | 200 | 46 ms | 2026-12-24T10:27:00Z | 720p |
| CT-N TV Conneticut | `VERIFIED_WORKING` | 5 | 200 | 44 ms | 2026-12-24T10:27:15Z | 720p |
| CTB Perth | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:05Z | connection error: ConnectError: All connection attempts failed |
| CTB Perth Movies Channel | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:05Z | no response within 10s |
| CTV | `VERIFIED_WORKING` | 5 | 200 | 203 ms | 2026-12-24T10:23:13Z | 480p |
| Daabaaru TV | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-24T10:23:09Z | 720p |
| Dabanga TV | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2026-12-24T10:25:36Z |  |
| DanceHits80 | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:14Z | no response within 10s |
| Das Erste | `VERIFIED_WORKING` | 5 | 200 | 549 ms | 2026-12-24T10:26:17Z | 1080p |
| DASDING 90.8 | `VERIFIED_WORKING` | 5 | 200 | 379 ms | 2026-12-24T10:23:39Z | 1080p |
| DBS TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:40Z | connection error: ConnectError: All connection attempts failed |
| DC Council Hearing Room 120 | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2026-12-24T10:26:02Z |  |
| DCC | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2026-12-24T10:27:00Z |  |
| Dens Food Channel | `VERIFIED_WORKING` | 5 | 200 | 992 ms | 2026-12-24T10:24:04Z |  |
| Detroit Channel 10 | `VERIFIED_WORKING` | 5 | 200 | 125 ms | 2026-12-24T10:26:02Z | 720p |
| Detroit Channel 21 | `VERIFIED_WORKING` | 5 | 200 | 66 ms | 2026-12-24T10:27:01Z | 720p |
| Detroit Channel 22 | `VERIFIED_WORKING` | 5 | 200 | 89 ms | 2026-12-24T10:27:16Z | 720p |
| Detroit Channel 68 | `VERIFIED_WORKING` | 5 | 200 | 135 ms | 2026-12-24T10:27:23Z | 720p |
| Digital Channel | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:10Z | no response within 10s |
| District of Columbia Network | `VERIFIED_WORKING` | 5 | 200 | 33 ms | 2026-12-24T10:27:14Z | 1080p |
| DKN | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2026-12-24T10:27:22Z | 1080p |
| DLTV 1 | `VERIFIED_WORKING` | 5 | 200 | 783 ms | 2026-12-24T10:25:39Z | 1080p |
| DLTV 10 | `VERIFIED_WORKING` | 5 | 200 | 758 ms | 2026-12-24T10:26:57Z | 1080p |
| DLTV 11 | `VERIFIED_WORKING` | 5 | 200 | 753 ms | 2026-12-24T10:27:17Z | 1080p |
| DLTV 12 | `VERIFIED_WORKING` | 5 | 200 | 755 ms | 2026-12-24T10:27:30Z | 1080p |
| DLTV 13 | `VERIFIED_WORKING` | 5 | 200 | 754 ms | 2026-12-24T10:27:38Z | 1080p |
| DLTV 14 | `VERIFIED_WORKING` | 5 | 200 | 744 ms | 2026-12-24T10:27:47Z | 1080p |
| DLTV 15 | `VERIFIED_WORKING` | 5 | 200 | 753 ms | 2026-12-24T10:27:55Z | 1080p |
| DLTV 2 | `VERIFIED_WORKING` | 5 | 200 | 776 ms | 2026-12-24T10:28:03Z | 1080p |
| DLTV 3 | `VERIFIED_WORKING` | 5 | 200 | 760 ms | 2026-12-24T10:28:11Z | 1080p |
| DLTV 4 | `VERIFIED_WORKING` | 5 | 200 | 776 ms | 2026-12-24T10:28:19Z | 1080p |
| DLTV 5 | `VERIFIED_WORKING` | 5 | 200 | 795 ms | 2026-12-24T10:28:28Z | 1080p |
| DLTV 6 | `VERIFIED_WORKING` | 5 | 200 | 760 ms | 2026-12-24T10:28:36Z | 1080p |
| DLTV 7 | `VERIFIED_WORKING` | 5 | 200 | 760 ms | 2026-12-24T10:28:44Z | 1080p |
| DLTV 8 | `VERIFIED_WORKING` | 5 | 200 | 756 ms | 2026-12-24T10:28:52Z | 1080p |
| DLTV 9 | `VERIFIED_WORKING` | 5 | 200 | 751 ms | 2026-12-24T10:29:00Z | 1080p |
| Dongguan Comprehensive News Channel | `VERIFIED_WORKING` | 5 | 200 | 943 ms | 2026-12-24T10:23:31Z |  |
| Dotto TV | `VERIFIED_WORKING` | 5 | 200 | 364 ms | 2026-12-24T10:25:06Z |  |
| Doyel TV | `VERIFIED_WORKING` | 5 | 200 | 75 ms | 2026-12-24T10:23:17Z | 1080p |
| DR1 | `GEO_RESTRICTED` | 2 | 403 | 71 ms | 2026-12-24T10:26:20Z | HTTP 403 for a stream known or hinted to be region-limited |
| DT Play | `VERIFIED_WORKING` | 5 | 200 | 603 ms | 2026-12-24T10:23:13Z |  |
| Dunya News | `VERIFIED_WORKING` | 5 | 200 | 1103 ms | 2026-12-24T10:25:00Z | 720p |
| Dunya News UK | `VERIFIED_WORKING` | 5 | 200 | 444 ms | 2026-12-24T10:25:56Z | 720p |
| DVB TV | `VERIFIED_WORKING` | 5 | 200 | 690 ms | 2026-12-24T10:24:50Z |  |
| DW Arabic | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2026-12-24T10:26:16Z | 1080p |
| DW English | `VERIFIED_WORKING` | 5 | 200 | 10 ms | 2026-12-24T10:26:15Z | 1080p |
| DW Español | `VERIFIED_WORKING` | 5 | 200 | 99 ms | 2026-12-24T10:26:16Z | 1080p |
| EBC General Education | `VERIFIED_WORKING` | 5 | 200 | 741 ms | 2026-12-24T10:24:26Z | 720p |
| EBC Lifelong Learning | `VERIFIED_WORKING` | 5 | 200 | 741 ms | 2026-12-24T10:26:51Z | 720p |
| EBS 1TV | `VERIFIED_WORKING` | 5 | 200 | 716 ms | 2026-12-24T10:24:27Z | 400p |
| EBS 2TV | `VERIFIED_WORKING` | 5 | 200 | 715 ms | 2026-12-24T10:26:51Z | 400p |
| EBS English | `VERIFIED_WORKING` | 5 | 200 | 718 ms | 2026-12-24T10:27:43Z | 400p |
| EBS Kids | `VERIFIED_WORKING` | 5 | 200 | 727 ms | 2026-12-24T10:27:13Z | 400p |
| EBS Plus 1 | `VERIFIED_WORKING` | 5 | 200 | 721 ms | 2026-12-24T10:27:35Z | 400p |
| EBS Plus 2 | `VERIFIED_WORKING` | 5 | 200 | 727 ms | 2026-12-24T10:27:25Z | 400p |
| ECO Television | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2026-12-24T10:24:59Z |  |
| Edessa TV | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2026-12-24T10:25:45Z | 1080p |
| Ekoturk | `VERIFIED_WORKING` | 5 | 200 | 555 ms | 2026-12-24T10:25:45Z | 720p |
| El 33 | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2026-12-24T10:27:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| El Seis 6 | `VERIFIED_WORKING` | 5 | 200 | 92 ms | 2026-12-24T10:23:43Z |  |
| El Toro TV | `VERIFIED_WORKING` | 5 | 200 | 425 ms | 2026-12-24T10:23:50Z | 1080p |
| eldo.TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:41Z | connection error: ConnectError: All connection attempts failed |
| Elektrika TV | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2026-12-24T10:23:38Z | 1080p |
| Elemental Channel | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2026-12-24T10:26:12Z |  |
| Elyssa TV | `VERIFIED_WORKING` | 5 | 200 | 307 ms | 2026-12-24T10:25:41Z | 1080p |
| EMI TV | `VERIFIED_WORKING` | 5 | 200 | 358 ms | 2026-12-24T10:25:06Z |  |
| Esport3 | `GEO_RESTRICTED` | 2 | 403 | 9 ms | 2026-12-24T10:27:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| ETB1 | `VERIFIED_WORKING` | 5 | 200 | 758 ms | 2026-12-24T10:26:21Z | 1080p |
| ETB2 | `VERIFIED_WORKING` | 5 | 200 | 783 ms | 2026-12-24T10:27:04Z | 1080p |
| ETV 2 | `VERIFIED_WORKING` | 5 | 200 | 495 ms | 2026-12-24T10:26:46Z |  |
| ETV | `VERIFIED_WORKING` | 5 | 200 | 515 ms | 2026-12-24T10:23:45Z |  |
| ETV+ | `VERIFIED_WORKING` | 5 | 200 | 494 ms | 2026-12-24T10:27:10Z |  |
| Euronews English | `VERIFIED_WORKING` | 5 | 200 | 99 ms | 2026-12-24T10:27:11Z | 720p |
| Euronews Français | `VERIFIED_WORKING` | 5 | 200 | 124 ms | 2026-12-24T10:27:21Z | 720p |
| Euronews Deutsch | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-24T10:27:29Z | 720p |
| Euronews Ελληνικά | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2026-12-24T10:27:45Z | 720p |
| Euronews Magyar | `VERIFIED_WORKING` | 5 | 200 | 129 ms | 2026-12-24T10:27:49Z | 720p |
| Euronews Italiano | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2026-12-24T10:27:38Z | 720p |
| Euronews | `VERIFIED_WORKING` | 5 | 200 | 128 ms | 2026-12-24T10:26:49Z | 720p |
| Euronews Português | `VERIFIED_WORKING` | 5 | 200 | 107 ms | 2026-12-24T10:27:41Z | 720p |
| Euronews Russian | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-24T10:23:56Z | 720p |
| Euronews Español | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-24T10:27:34Z | 720p |
| Farra Play | `VERIFIED_WORKING` | 5 | 200 | 26 ms | 2026-12-24T10:25:04Z |  |
| Fieri Tv | `VERIFIED_WORKING` | 5 | 200 | 93 ms | 2026-12-24T10:23:01Z | 720p |
| Finest TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:39Z | no response within 10s |
| FINTECH.TV | `VERIFIED_WORKING` | 5 | 200 | 83 ms | 2026-12-24T10:26:02Z | 1080p |
| FNX | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2026-12-24T10:26:42Z | 1080p |
| Folk TV | `UNAVAILABLE` | 2 | 404 | 335 ms | 2026-12-24T10:26:52Z | HTTP 404 (stream not found) |
| Folketinget TV | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-24T10:26:20Z | 1084p |
| Folklore TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:59Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Fortis TV | `VERIFIED_WORKING` | 5 | 200 | 280 ms | 2026-12-24T10:24:52Z |  |
| Fox News Radio | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2026-12-24T10:26:02Z | 720p |
| Fox Weather | `VERIFIED_WORKING` | 5 | 200 | 67 ms | 2026-12-24T10:26:02Z | 720p |
| France 24 Arabic | `VERIFIED_WORKING` | 5 | 200 | 133 ms | 2026-12-24T10:27:23Z |  |
| France 24 English | `VERIFIED_WORKING` | 5 | 200 | 17 ms | 2026-12-24T10:26:21Z |  |
| France 24 Español | `VERIFIED_WORKING` | 5 | 200 | 101 ms | 2026-12-24T10:27:17Z |  |
| France 24 Français | `VERIFIED_WORKING` | 5 | 200 | 95 ms | 2026-12-24T10:27:03Z |  |
| Frikanalen | `UNAVAILABLE` | 2 | 404 | 345 ms | 2026-12-24T10:24:58Z | HTTP 404 (stream not found) |
| FS1 Salzburg | `VERIFIED_WORKING` | 5 | 200 | 334 ms | 2026-12-24T10:23:04Z |  |
| Fun Vision | `UNAVAILABLE` | 3 | 200 | 441 ms | 2026-12-24T10:26:09Z | variant playlist: HTTP 404 (stream not found) |
| FX 1 | `TIMEOUT` | 2 | – | – | 2026-12-24T10:24:20Z | no response within 10s |
| FX 2 | `VERIFIED_WORKING` | 5 | 200 | 269 ms | 2026-12-24T10:24:20Z |  |
| Galaxy TV | `VERIFIED_WORKING` | 5 | 200 | 117 ms | 2026-12-24T10:24:53Z | 720p |
| Gi Television | `VERIFIED_WORKING` | 5 | 200 | 127 ms | 2026-12-24T10:26:20Z |  |
| Gillette Public Access Television Channel 189 | `TIMEOUT` | 2 | – | – | 2026-12-24T10:26:02Z | no response within 10s |
| Gillette Public Access Television Channel 190 | `TIMEOUT` | 2 | – | – | 2026-12-24T10:27:03Z | no response within 10s |
| Gillette Public Access Television Channel 192 | `TIMEOUT` | 2 | – | – | 2026-12-24T10:27:28Z | no response within 10s |
| GIT | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:50Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Goierri Irrati Telebista | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-24T10:23:51Z |  |
| Gorodskoy telekanal | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:15Z | no response within 10s |
| Govorit Moskva | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:15Z | no response within 10s |
| Grand Cinema | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-24T10:25:45Z |  |
| Guangzhou TV | `VERIFIED_WORKING` | 5 | 200 | 1888 ms | 2026-12-24T10:23:31Z |  |
| Guarantee News | `VERIFIED_WORKING` | 5 | 200 | 695 ms | 2026-12-24T10:24:07Z |  |
| Guizhou TV | `VERIFIED_WORKING` | 5 | 200 | 791 ms | 2026-12-24T10:23:31Z |  |
| GZT | `VERIFIED_WORKING` | 5 | 200 | 282 ms | 2026-12-24T10:26:39Z | 1080p |
| Hamdard TV | `VERIFIED_WORKING` | 5 | 200 | 1162 ms | 2026-12-24T10:23:19Z | 720p |
| Harbin Comprehensive News Channel | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:23:32Z | DNS resolution failed for stream.hrbtv.net: [Errno -5] No address associated with hostname |
| HC2 TV | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:23:12Z | DNS resolution failed for stream.hc2tv.bj: [Errno -2] Name or service not known |
| HCTV Educational Access Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:43Z | connection error: ConnectError: All connection attempts failed |
| HKTV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:03Z | connection error: ConnectError: All connection attempts failed |
| HLAJ-DTV | `UNAVAILABLE` | 2 | 404 | 1014 ms | 2026-12-24T10:24:28Z | HTTP 404 (stream not found) |
| HLAN-DTV | `VERIFIED_WORKING` | 5 | 200 | 1035 ms | 2026-12-24T10:24:28Z | 1080p |
| HLCG-DTV | `VERIFIED_WORKING` | 5 | 200 | 1032 ms | 2026-12-24T10:24:28Z | 720p |
| HLCN-DTV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:24:28Z | no response within 10s |
| HLCQ-DTV | `VERIFIED_WORKING` | 5 | 200 | 964 ms | 2026-12-24T10:24:29Z | 720p |
| HLDG-DTV | `UNKNOWN` | 2 | 403 | 637 ms | 2026-12-24T10:24:29Z | HTTP 403 forbidden (could be regional limits or access control) |
| HLDH-DTV | `VERIFIED_WORKING` | 5 | 200 | 984 ms | 2026-12-24T10:24:30Z | 720p |
| HLDP-DTV | `VERIFIED_WORKING` | 5 | 200 | 813 ms | 2026-12-24T10:24:33Z | 720p |
| HLKJ-DTV | `VERIFIED_WORKING` | 5 | 200 | 861 ms | 2026-12-24T10:24:34Z |  |
| HOY TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:23Z | connection error: ConnectError: All connection attempts failed |
| Huacho Peru TV | `VERIFIED_WORKING` | 5 | 200 | 435 ms | 2026-12-24T10:24:59Z |  |
| Huelva TV | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-24T10:23:51Z | 1080p |
| Hunan TV | `VERIFIED_WORKING` | 5 | 200 | 847 ms | 2026-12-24T10:23:32Z |  |
| Hunedoara 1 | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2026-12-24T10:25:06Z |  |
| Hype Radio TV | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-24T10:23:37Z | 1080p |
| I-UA.tv | `UNAVAILABLE` | 2 | 404 | 395 ms | 2026-12-24T10:25:50Z | HTTP 404 (stream not found) |
| IBC 24 | `VERIFIED_WORKING` | 5 | 200 | 1177 ms | 2026-12-24T10:24:08Z | 1080p |
| ICN Digital | `VERIFIED_WORKING` | 5 | 200 | 28 ms | 2026-12-24T10:24:00Z |  |
| ICONE TV | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2026-12-24T10:23:12Z |  |
| Ictimai TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:06Z | no response within 10s |
| iHypnosis TV | `VERIFIED_WORKING` | 5 | 200 | 293 ms | 2026-12-24T10:25:57Z | 360p |
| Ilke TV | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2026-12-24T10:25:46Z |  |
| Imagen FM 105.1 | `VERIFIED_WORKING` | 5 | 200 | 163 ms | 2026-12-24T10:24:01Z | 720p |
| Impact TV Dance | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2026-12-24T10:25:06Z |  |
| Impact TV Manele | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2026-12-24T10:26:54Z |  |
| India Today | `VERIFIED_WORKING` | 5 | 200 | 309 ms | 2026-12-24T10:26:24Z | 720p |
| India TV | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2026-12-24T10:24:08Z | 720p |
| Interalmeria TV | `VERIFIED_WORKING` | 5 | 200 | 324 ms | 2026-12-24T10:23:52Z |  |
| Intermedia TV | `VERIFIED_WORKING` | 5 | 200 | 342 ms | 2026-12-24T10:25:08Z |  |
| Ionian TV | `VERIFIED_WORKING` | 5 | 200 | 535 ms | 2026-12-24T10:24:00Z | 1080p |
| IraneFarda TV | `VERIFIED_WORKING` | 5 | 200 | 247 ms | 2026-12-24T10:25:58Z |  |
| Iris | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:27:09Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| IRT | `VERIFIED_WORKING` | 5 | 200 | 473 ms | 2026-12-24T10:25:51Z | 576p |
| Istoki | `VERIFIED_WORKING` | 5 | 200 | 424 ms | 2026-12-24T10:25:15Z | 576p |
| Italia 1 | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:27:19Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Italia 2 | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:27:24Z | DNS resolution failed for live3-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| Itel TV Canal 2 | `VERIFIED_WORKING` | 5 | 200 | 502 ms | 2026-12-24T10:23:02Z |  |
| Jazz TV | `UNAVAILABLE` | 2 | 404 | 330 ms | 2026-12-24T10:27:11Z | HTTP 404 (stream not found) |
| JC1 | `VERIFIED_WORKING` | 5 | 200 | 352 ms | 2026-12-24T10:23:38Z |  |
| Jiangsu Public & News Channel | `VERIFIED_WORKING` | 5 | 200 | 813 ms | 2026-12-24T10:23:32Z |  |
| Jin TV | `VERIFIED_WORKING` | 5 | 200 | 408 ms | 2026-12-24T10:24:54Z |  |
| Jingmen Comprehensive News Channel | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:32Z | connection error: ConnectError: All connection attempts failed |
| Jogja TV | `VERIFIED_WORKING` | 5 | 200 | 970 ms | 2026-12-24T10:24:04Z |  |
| K100 | `VERIFIED_WORKING` | 5 | 200 | 319 ms | 2026-12-24T10:24:22Z | 720p |
| Kalu TV | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2026-12-24T10:23:33Z | 720p |
| Kameme TV | `VERIFIED_WORKING` | 5 | 200 | 210 ms | 2026-12-24T10:24:24Z |  |
| Kan 11 | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:23Z | connection error: ConnectError: All connection attempts failed |
| Kanal 0 | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:08Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Kanal 7 | `AUTH_REQUIRED` | 4 | 200 | 265 ms | 2026-12-24T10:26:39Z | segment: HTTP 401 (authentication required) |
| Kanal 8 | `VERIFIED_WORKING` | 5 | 200 | 365 ms | 2026-12-24T10:24:49Z |  |
| Kanal D | `UNAVAILABLE` | 2 | 404 | 349 ms | 2026-12-24T10:25:08Z | HTTP 404 (stream not found) |
| KBS TV | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2026-12-24T10:25:54Z | 720p |
| KCL TV | `VERIFIED_WORKING` | 5 | 200 | 429 ms | 2026-12-24T10:26:25Z |  |
| Kemet TV | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:23:26Z | DNS resolution failed for kemettv.cm: [Errno -3] Temporary failure in name resolution |
| KiKA | `VERIFIED_WORKING` | 5 | 200 | 315 ms | 2026-12-24T10:26:18Z | 1080p |
| KpopTV Play | `VERIFIED_WORKING` | 5 | 200 | 28 ms | 2026-12-24T10:23:14Z |  |
| Kriti TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:22Z | connection error: ConnectError: All connection attempts failed |
| KTK | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:35Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 951 ms | 2026-12-24T10:24:35Z | 1080p |
| KTV | `VERIFIED_WORKING` | 5 | 200 | 279 ms | 2026-12-24T10:25:54Z | 1080p |
| Kudus TV | `GEO_RESTRICTED` | 2 | 403 | 43 ms | 2026-12-24T10:25:47Z | HTTP 403 for a stream known or hinted to be region-limited |
| KVF Sjónvarp | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-24T10:26:21Z | 1080p |
| La 1 | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2026-12-24T10:27:32Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Canarias | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2026-12-24T10:27:07Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 1 Catalunya | `GEO_RESTRICTED` | 2 | 403 | 8 ms | 2026-12-24T10:27:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| La 2 | `UNKNOWN` | 2 | 403 | 7 ms | 2026-12-24T10:27:34Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Canarias | `UNKNOWN` | 2 | 403 | 7 ms | 2026-12-24T10:23:52Z | HTTP 403 forbidden (could be regional limits or access control) |
| La 2 Catalunya | `UNKNOWN` | 2 | 403 | 8 ms | 2026-12-24T10:26:46Z | HTTP 403 forbidden (could be regional limits or access control) |
| La Otra | `UNAVAILABLE` | 2 | 400 | 12 ms | 2026-12-24T10:26:21Z | HTTP 400 |
| La Tremenda TV | `VERIFIED_WORKING` | 5 | 200 | 62 ms | 2026-12-24T10:24:59Z |  |
| La5 | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2026-12-24T10:26:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| Laboral TV | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:23:15Z | DNS resolution failed for tv.laboralsst.com.br: [Errno -2] Name or service not known |
| Lakewood Channel 8 | `UNAVAILABLE` | 2 | 404 | 165 ms | 2026-12-24T10:26:03Z | HTTP 404 (stream not found) |
| Lang Son TV | `VERIFIED_WORKING` | 5 | 200 | 692 ms | 2026-12-24T10:26:08Z | 1080p |
| Larivision TV | `VERIFIED_WORKING` | 5 | 200 | 175 ms | 2026-12-24T10:23:44Z |  |
| Laura Dave Media TV | `VERIFIED_WORKING` | 5 | 200 | 274 ms | 2026-12-24T10:23:27Z | 720p |
| Law & Crime | `UNAVAILABLE` | 3 | 200 | 28 ms | 2026-12-24T10:26:03Z | variant playlist: HTTP 404 (stream not found) |
| Le Figaro TV Ile-de-France | `UNAVAILABLE` | 3 | 200 | 33 ms | 2026-12-24T10:23:58Z | connection error: ConnectError |
| Legislative Assembly of El Salvador | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:37Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Lenca TV | `VERIFIED_WORKING` | 5 | 200 | 153 ms | 2026-12-24T10:24:01Z | 720p |
| LibelulaChile TV | `VERIFIED_WORKING` | 5 | 200 | 335 ms | 2026-12-24T10:23:20Z | 720p |
| Littleton 8 TV | `UNAVAILABLE` | 2 | 404 | 185 ms | 2026-12-24T10:26:04Z | HTTP 404 (stream not found) |
| LIVExLIVE | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:04Z | connection error: ConnectError: All connection attempts failed |
| Love TV | `UNAVAILABLE` | 2 | 404 | 348 ms | 2026-12-24T10:27:20Z | HTTP 404 (stream not found) |
| LRT Klasika | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-24T10:24:41Z | 1080p |
| LRT Lituanica | `VERIFIED_WORKING` | 5 | 200 | 108 ms | 2026-12-24T10:26:52Z | 1080p |
| LRT Opus | `VERIFIED_WORKING` | 5 | 200 | 106 ms | 2026-12-24T10:27:12Z | 1080p |
| LRT Plius | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2026-12-24T10:27:22Z | HTTP 403 for a stream known or hinted to be region-limited |
| LRT Radijas | `VERIFIED_WORKING` | 5 | 200 | 99 ms | 2026-12-24T10:27:26Z | 1080p |
| LRT TV | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:24:41Z | DNS resolution failed for stream-syncwords.lrt.lt: [Errno -2] Name or service not known |
| LTV7 | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:31Z | connection error: ConnectError: All connection attempts failed |
| Luna TV Canal 53 | `VERIFIED_WORKING` | 5 | 200 | 401 ms | 2026-12-24T10:23:44Z |  |
| Luxembourg Global Radio TV | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2026-12-24T10:24:42Z | 720p |
| M-Net HD | `INVALID_STREAM` | 3 | 200 | 282 ms | 2026-12-24T10:24:49Z | unexpected content type text/html |
| M-Net Info | `INVALID_STREAM` | 3 | 200 | 289 ms | 2026-12-24T10:26:53Z | unexpected content type text/html |
| M-Net Kids | `INVALID_STREAM` | 3 | 200 | 254 ms | 2026-12-24T10:24:50Z | unexpected content type text/html |
| M-Net Sport | `INVALID_STREAM` | 3 | 200 | 281 ms | 2026-12-24T10:27:12Z | unexpected content type text/html |
| Maah TV | `VERIFIED_WORKING` | 5 | 200 | 266 ms | 2026-12-24T10:24:52Z |  |
| Maestrat TV | `UNKNOWN` | 2 | 403 | 23 ms | 2026-12-24T10:23:52Z | HTTP 403 forbidden (could be regional limits or access control) |
| MagentaMusik 360 | `UNKNOWN` | 2 | 403 | 25 ms | 2026-12-24T10:23:40Z | HTTP 403 forbidden (could be regional limits or access control) |
| Matele | `VERIFIED_WORKING` | 5 | 200 | 288 ms | 2026-12-24T10:23:08Z | 1080p |
| Maxima TV | `UNAVAILABLE` | 2 | 404 | 14 ms | 2026-12-24T10:26:07Z | HTTP 404 (stream not found) |
| MBC Brasil TV | `INVALID_STREAM` | 3 | 200 | 246 ms | 2026-12-24T10:23:15Z | manifest: body does not start with #EXTM3U |
| MCOT HD | `VERIFIED_WORKING` | 5 | 200 | 440 ms | 2026-12-24T10:25:39Z |  |
| MDR Sachsen | `GEO_RESTRICTED` | 2 | 403 | 279 ms | 2026-12-24T10:26:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Sachsen-Anhalt | `GEO_RESTRICTED` | 2 | 403 | 312 ms | 2026-12-24T10:26:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| MDR Thüringen | `GEO_RESTRICTED` | 2 | 403 | 275 ms | 2026-12-24T10:26:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| Mercurio Noticias | `VERIFIED_WORKING` | 5 | 200 | 20 ms | 2026-12-24T10:23:03Z |  |
| Meta Film TV | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2026-12-24T10:24:20Z |  |
| Metaleitor TV | `UNKNOWN` | 2 | 403 | 57 ms | 2026-12-24T10:26:44Z | HTTP 403 forbidden (could be regional limits or access control) |
| Meteonews | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2026-12-24T10:23:20Z |  |
| Milenial TV | `VERIFIED_WORKING` | 5 | 200 | 105 ms | 2026-12-24T10:24:59Z |  |
| Mir Belogorya | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:16Z | no response within 10s |
| MNB | `VERIFIED_WORKING` | 5 | 200 | 687 ms | 2026-12-24T10:24:50Z |  |
| MNB Mongoliin Medee | `VERIFIED_WORKING` | 5 | 200 | 782 ms | 2026-12-24T10:26:53Z |  |
| MNB Sport | `VERIFIED_WORKING` | 5 | 200 | 669 ms | 2026-12-24T10:27:15Z |  |
| MNB World | `VERIFIED_WORKING` | 5 | 200 | 720 ms | 2026-12-24T10:27:25Z |  |
| Moj TV | `VERIFIED_WORKING` | 5 | 200 | 298 ms | 2026-12-24T10:25:47Z |  |
| Moldova 1 | `VERIFIED_WORKING` | 5 | 200 | 395 ms | 2026-12-24T10:24:44Z | 1080p |
| Moldova 2 | `VERIFIED_WORKING` | 5 | 200 | 399 ms | 2026-12-24T10:26:53Z | 1080p |
| Moldova TV | `VERIFIED_WORKING` | 5 | 200 | 418 ms | 2026-12-24T10:24:44Z | 1080p |
| Momento24 | `VERIFIED_WORKING` | 5 | 200 | 333 ms | 2026-12-24T10:23:34Z |  |
| Monaco Info | `VERIFIED_WORKING` | 5 | 200 | 258 ms | 2026-12-24T10:24:44Z |  |
| Mora-Net TV | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2026-12-24T10:24:04Z |  |
| Mosaique FM | `VERIFIED_WORKING` | 5 | 200 | 447 ms | 2026-12-24T10:25:41Z |  |
| MSJ TV | `VERIFIED_WORKING` | 5 | 200 | 767 ms | 2026-12-24T10:24:27Z |  |
| MTC | `VERIFIED_WORKING` | 5 | 200 | 268 ms | 2026-12-24T10:26:04Z |  |
| MTV Guyana | `VERIFIED_WORKING` | 5 | 200 | 251 ms | 2026-12-24T10:24:00Z | 1080p |
| Nanduti | `UNKNOWN` | 2 | 403 | 57 ms | 2026-12-24T10:25:05Z | HTTP 403 forbidden (could be regional limits or access control) |
| Nano | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:16Z | no response within 10s |
| Nar-TV | `VERIFIED_WORKING` | 5 | 200 | 426 ms | 2026-12-24T10:23:55Z | 360p |
| Nasa TV | `VERIFIED_WORKING` | 5 | 200 | 115 ms | 2026-12-24T10:27:25Z |  |
| Nasul TV | `VERIFIED_WORKING` | 5 | 200 | 407 ms | 2026-12-24T10:25:08Z |  |
| Natick Education Channel | `VERIFIED_WORKING` | 5 | 200 | 134 ms | 2026-12-24T10:26:04Z | 720p |
| Natick Government Channel | `VERIFIED_WORKING` | 5 | 200 | 33 ms | 2026-12-24T10:27:02Z | 720p |
| Natick Public Access Channel | `VERIFIED_WORKING` | 5 | 200 | 30 ms | 2026-12-24T10:27:17Z | 720p |
| National Iranian Congress TV | `VERIFIED_WORKING` | 5 | 200 | 411 ms | 2026-12-24T10:26:04Z |  |
| Navahang TV | `VERIFIED_WORKING` | 5 | 200 | 267 ms | 2026-12-24T10:23:55Z |  |
| NDR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:40Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Mecklenburg-Vorpommern | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:45Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Niedersachsen | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:07Z | connection error: ConnectError: All connection attempts failed |
| NDR Fernsehen Schleswig-Holstein | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:19Z | connection error: ConnectError: All connection attempts failed |
| NDTV 24x7 | `VERIFIED_WORKING` | 5 | 200 | 313 ms | 2026-12-24T10:26:24Z | 720p |
| NDTV Profit | `VERIFIED_WORKING` | 5 | 200 | 320 ms | 2026-12-24T10:26:24Z | 1080p |
| Nei Monggol TV 2 Mongolian Culture Channel | `VERIFIED_WORKING` | 5 | 200 | 1625 ms | 2026-12-24T10:26:45Z |  |
| Nei Monggol TV | `VERIFIED_WORKING` | 5 | 200 | 544 ms | 2026-12-24T10:23:32Z |  |
| Nevskiy | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:13Z | connection error: ConnectError: All connection attempts failed |
| News 24 | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-24T10:23:01Z | 1080p |
| News Central | `VERIFIED_WORKING` | 5 | 200 | 518 ms | 2026-12-24T10:24:53Z | 720p |
| NHK World-Japan | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2026-12-24T10:26:29Z | 720p |
| NickOnline | `INVALID_STREAM` | 3 | 218 | 120 ms | 2026-12-24T10:23:15Z | manifest: body does not start with #EXTM3U |
| Nopola News | `VERIFIED_WORKING` | 5 | 200 | 617 ms | 2026-12-24T10:23:55Z | 1080p |
| NordTV24 | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2026-12-24T10:26:19Z | 1080p |
| NosTV Bonaire 2 | `VERIFIED_WORKING` | 5 | 200 | 175 ms | 2026-12-24T10:23:13Z |  |
| Novosadska TV | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2026-12-24T10:25:10Z |  |
| NRK Super | `GEO_RESTRICTED` | 2 | 403 | 39 ms | 2026-12-24T10:26:32Z | HTTP 403 for a stream known or hinted to be region-limited |
| NRWision | `VERIFIED_WORKING` | 5 | 200 | 550 ms | 2026-12-24T10:23:40Z | 1080p |
| NTD TV Asia-Pacific | `VERIFIED_WORKING` | 5 | 200 | 86 ms | 2026-12-24T10:27:01Z |  |
| NTD TV Canada | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2026-12-24T10:27:15Z |  |
| NTD TV China | `VERIFIED_WORKING` | 5 | 200 | 84 ms | 2026-12-24T10:27:23Z |  |
| NTD TV | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2026-12-24T10:26:04Z |  |
| NW Economie | `UNKNOWN` | 2 | 403 | 28 ms | 2026-12-24T10:25:37Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info 2 | `UNKNOWN` | 2 | 403 | 25 ms | 2026-12-24T10:27:13Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Info | `UNKNOWN` | 2 | 403 | 26 ms | 2026-12-24T10:26:57Z | HTTP 403 forbidden (could be regional limits or access control) |
| NW Magazine | `UNKNOWN` | 2 | 403 | 33 ms | 2026-12-24T10:27:20Z | HTTP 403 forbidden (could be regional limits or access control) |
| OcioNews TV | `VERIFIED_WORKING` | 5 | 200 | 363 ms | 2026-12-24T10:23:52Z | 1080p |
| Oizmendi Telebista | `VERIFIED_WORKING` | 5 | 200 | 259 ms | 2026-12-24T10:23:52Z |  |
| OK Kiel | `VERIFIED_WORKING` | 5 | 200 | 630 ms | 2026-12-24T10:23:41Z |  |
| OK Trier | `GEO_RESTRICTED` | 2 | 403 | 352 ms | 2026-12-24T10:23:42Z | HTTP 403 for a stream known or hinted to be region-limited |
| OK54 | `GEO_RESTRICTED` | 2 | 403 | 353 ms | 2026-12-24T10:26:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| Oli TV | `VERIFIED_WORKING` | 5 | 200 | 1067 ms | 2026-12-24T10:24:09Z | 1080p |
| ONDA DIGITAL | `VERIFIED_WORKING` | 5 | 200 | 126 ms | 2026-12-24T10:24:59Z | 1080p |
| ONE | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:19Z | connection error: ConnectError: All connection attempts failed |
| Orange Government Access TV | `VERIFIED_WORKING` | 5 | 200 | 144 ms | 2026-12-24T10:27:24Z | 1080p |
| Orbita TV | `VERIFIED_WORKING` | 5 | 200 | 231 ms | 2026-12-24T10:25:52Z |  |
| ORF 2 | `GEO_RESTRICTED` | 2 | 403 | 579 ms | 2026-12-24T10:23:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| ORF III | `VERIFIED_WORKING` | 5 | 200 | 347 ms | 2026-12-24T10:23:00Z |  |
| ORF Kids | `VERIFIED_WORKING` | 4 | 200 | 445 ms | 2026-12-24T10:23:00Z |  |
| Osorno TV | `VERIFIED_WORKING` | 5 | 200 | 376 ms | 2026-12-24T10:23:20Z | 720p |
| OUN | `VERIFIED_WORKING` | 5 | 200 | 615 ms | 2026-12-24T10:24:35Z |  |
| OXIR TV | `VERIFIED_WORKING` | 5 | 200 | 260 ms | 2026-12-24T10:24:20Z |  |
| Palestine Al Yawm | `VERIFIED_WORKING` | 5 | 200 | 543 ms | 2026-12-24T10:24:38Z | 720p |
| Palitra News | `VERIFIED_WORKING` | 5 | 200 | 584 ms | 2026-12-24T10:23:59Z |  |
| Palm Beaches TV | `VERIFIED_WORKING` | 5 | 200 | 56 ms | 2026-12-24T10:26:04Z | 720p |
| Pamir TV | `VERIFIED_WORKING` | 5 | 200 | 50 ms | 2026-12-24T10:23:19Z |  |
| Paraguay TV | `VERIFIED_WORKING` | 5 | 200 | 1833 ms | 2026-12-24T10:25:05Z | 1080p |
| Parranda Vallenata | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-24T10:26:45Z |  |
| Patefona TV | `VERIFIED_WORKING` | 5 | 200 | 327 ms | 2026-12-24T10:24:05Z |  |
| PBS Kids Alaska | `VERIFIED_WORKING` | 5 | 200 | 34 ms | 2026-12-24T10:27:24Z | 720p |
| PBS Kids Hawaii | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2026-12-24T10:27:31Z | 720p |
| PBS Kids Mountain | `VERIFIED_WORKING` | 5 | 200 | 35 ms | 2026-12-24T10:27:02Z | 720p |
| PBS Kids Pacific | `VERIFIED_WORKING` | 5 | 200 | 47 ms | 2026-12-24T10:27:17Z | 720p |
| PBS Kids | `VERIFIED_WORKING` | 5 | 200 | 38 ms | 2026-12-24T10:26:05Z | 720p |
| PBS | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:05Z | connection error: ConnectError: All connection attempts failed |
| Peer TV Alto Adige | `VERIFIED_WORKING` | 5 | 200 | 305 ms | 2026-12-24T10:24:23Z |  |
| Peer TV South Tyrol | `VERIFIED_WORKING` | 5 | 200 | 378 ms | 2026-12-24T10:26:50Z |  |
| Peer TV Sudtirol | `VERIFIED_WORKING` | 5 | 200 | 360 ms | 2026-12-24T10:27:12Z |  |
| Pershiy XTV Media | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:52Z | no response within 10s |
| Perviy otdel | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:21Z | connection error: ConnectError: All connection attempts failed |
| Pes | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:26Z | connection error: ConnectError: All connection attempts failed |
| phoenix | `GEO_RESTRICTED` | 2 | 403 | 273 ms | 2026-12-24T10:26:18Z | HTTP 403 for a stream known or hinted to be region-limited |
| Pleasant Programming | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:22Z | connection error: ConnectError: All connection attempts failed |
| Pointe TV | `VERIFIED_WORKING` | 5 | 200 | 104 ms | 2026-12-24T10:23:00Z |  |
| Polar TV | `VERIFIED_WORKING` | 5 | 200 | 616 ms | 2026-12-24T10:23:39Z | 1080p |
| Power Dance | `VERIFIED_WORKING` | 5 | 200 | 880 ms | 2026-12-24T10:25:47Z | 1080p |
| Power Love | `VERIFIED_WORKING` | 5 | 200 | 872 ms | 2026-12-24T10:26:58Z | 1080p |
| Power TV | `VERIFIED_WORKING` | 5 | 200 | 863 ms | 2026-12-24T10:27:17Z | 1080p |
| PowerTurk Akustik | `VERIFIED_WORKING` | 5 | 200 | 856 ms | 2026-12-24T10:27:26Z | 1080p |
| PowerTurk Slow | `VERIFIED_WORKING` | 5 | 200 | 825 ms | 2026-12-24T10:27:33Z | 1080p |
| PowerTurk Taptaze | `VERIFIED_WORKING` | 5 | 200 | 872 ms | 2026-12-24T10:27:40Z | 1080p |
| PowerTurk TV | `VERIFIED_WORKING` | 5 | 200 | 867 ms | 2026-12-24T10:27:45Z | 1080p |
| PPP TV | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-24T10:24:24Z | 720p |
| Prag News | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2026-12-24T10:24:10Z | 720p |
| Privesc.Eu TV | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2026-12-24T10:24:46Z | 1080p |
| PRO TV Chisinau | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:46Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Qatar Television | `VERIFIED_WORKING` | 5 | 200 | 411 ms | 2026-12-24T10:26:33Z | 1080p |
| Qatar Television 2 | `VERIFIED_WORKING` | 5 | 200 | 439 ms | 2026-12-24T10:27:05Z | 1080p |
| Qatar Television The Holy Quran | `VERIFIED_WORKING` | 5 | 200 | 142 ms | 2026-12-24T10:27:18Z |  |
| Qmusic | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:55Z | connection error: ConnectError: All connection attempts failed |
| Qonaev Media | `TIMEOUT` | 2 | – | – | 2026-12-24T10:24:37Z | no response within 10s |
| QPVN | `VERIFIED_WORKING` | 5 | 200 | 840 ms | 2026-12-24T10:26:08Z | 1080p |
| QTV Gambia | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:59Z | no response within 10s |
| Quantum | `VERIFIED_WORKING` | 5 | 200 | 135 ms | 2026-12-24T10:25:37Z | 720p |
| Radio 3 | `UNKNOWN` | 2 | 403 | 6 ms | 2026-12-24T10:27:23Z | HTTP 403 forbidden (could be regional limits or access control) |
| Radio 350 | `VERIFIED_WORKING` | 5 | 200 | 341 ms | 2026-12-24T10:24:55Z |  |
| Radio Ideal | `VERIFIED_WORKING` | 5 | 200 | 151 ms | 2026-12-24T10:24:01Z |  |
| Radio Italia TV | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-24T10:24:23Z | 576p |
| Radio Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 536 ms | 2026-12-24T10:23:21Z | 1080p |
| RadioNL TV | `VERIFIED_WORKING` | 5 | 200 | 397 ms | 2026-12-24T10:24:56Z | 1080p |
| Radiowa Czworka | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2026-12-24T10:25:02Z | 1080p |
| Rai 1 | `GEO_RESTRICTED` | 2 | 403 | 125 ms | 2026-12-24T10:27:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 2 | `GEO_RESTRICTED` | 2 | 403 | 177 ms | 2026-12-24T10:27:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 3 | `GEO_RESTRICTED` | 2 | 403 | 294 ms | 2026-12-24T10:24:23Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai 4 | `UNKNOWN` | 2 | 403 | 158 ms | 2026-12-24T10:24:24Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai 5 | `GEO_RESTRICTED` | 2 | 403 | 140 ms | 2026-12-24T10:27:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Gulp | `UNKNOWN` | 2 | 403 | 160 ms | 2026-12-24T10:26:49Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rai Movie | `GEO_RESTRICTED` | 2 | 403 | 172 ms | 2026-12-24T10:27:28Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai News 24 | `VERIFIED_WORKING` | 5 | 200 | 10 ms | 2026-12-24T10:26:26Z | 1080p |
| Rai Premium | `GEO_RESTRICTED` | 2 | 403 | 165 ms | 2026-12-24T10:27:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Scuola | `GEO_RESTRICTED` | 2 | 403 | 127 ms | 2026-12-24T10:27:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Sport | `GEO_RESTRICTED` | 2 | 403 | 122 ms | 2026-12-24T10:27:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai Storia | `GEO_RESTRICTED` | 2 | 403 | 210 ms | 2026-12-24T10:27:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rai YoYo | `GEO_RESTRICTED` | 2 | 403 | 117 ms | 2026-12-24T10:27:34Z | HTTP 403 for a stream known or hinted to be region-limited |
| Rakosmente TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:24:04Z | no response within 10s |
| Rally TV | `VERIFIED_WORKING` | 5 | 200 | 15 ms | 2026-12-24T10:26:05Z | 1080p |
| rbb Fernsehen Berlin | `GEO_RESTRICTED` | 2 | 403 | 271 ms | 2026-12-24T10:26:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| rbb Fernsehen Brandenburg | `GEO_RESTRICTED` | 2 | 403 | 285 ms | 2026-12-24T10:26:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| RBK-TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:17Z | no response within 10s |
| RCTV3 | `VERIFIED_WORKING` | 5 | 200 | 269 ms | 2026-12-24T10:26:05Z | 1080p |
| Realitatea Plus | `VERIFIED_WORKING` | 5 | 200 | 336 ms | 2026-12-24T10:25:08Z | 720p |
| Red Bull TV | `UNAVAILABLE` | 3 | 200 | 101 ms | 2026-12-24T10:23:00Z | variant playlist: HTTP 404 (stream not found) |
| RiC | `VERIFIED_WORKING` | 5 | 200 | 503 ms | 2026-12-24T10:26:18Z | 1080p |
| Rioni TV 2 | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2026-12-24T10:23:59Z |  |
| RNE para todos | `UNKNOWN` | 2 | 403 | 7 ms | 2026-12-24T10:27:28Z | HTTP 403 forbidden (could be regional limits or access control) |
| Rock TV | `UNAVAILABLE` | 2 | 404 | 330 ms | 2026-12-24T10:27:33Z | HTTP 404 (stream not found) |
| RTHK TV 31 | `VERIFIED_WORKING` | 5 | 200 | 775 ms | 2026-12-24T10:26:22Z | 1080p |
| RTHK TV 32 | `UNKNOWN` | 2 | 403 | 70 ms | 2026-12-24T10:26:23Z | HTTP 403 forbidden (could be regional limits or access control) |
| RTL Gold | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2026-12-24T10:24:43Z | 1080p |
| RTL Tele Letzebuerg | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:43Z | connection error: ConnectError: All connection attempts failed |
| RTL Web Radio TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:43Z | connection error: ConnectError: All connection attempts failed |
| RTL Zwee | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:51Z | connection error: ConnectError: All connection attempts failed |
| RTNB Divertissement | `VERIFIED_WORKING` | 5 | 200 | 303 ms | 2026-12-24T10:23:08Z | 480p |
| RTNB TV | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-24T10:23:09Z | 480p |
| RTRS plus | `UNKNOWN` | 3 | 200 | 650 ms | 2026-12-24T10:23:07Z | variant playlist: HTTP 403 forbidden (could be regional limits or access control) |
| RTRS TV | `UNAVAILABLE` | 2 | 404 | 321 ms | 2026-12-24T10:23:07Z | HTTP 404 (stream not found) |
| RTV Drenthe | `VERIFIED_WORKING` | 5 | 200 | 158 ms | 2026-12-24T10:24:56Z | 1080p |
| RTV Noord | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:32Z | connection error: ConnectError: All connection attempts failed |
| RTV Novi Pazar | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-24T10:25:11Z |  |
| RTV Utrecht | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2026-12-24T10:26:32Z | 1080p |
| RTV Zenica | `UNAVAILABLE` | 2 | 404 | 304 ms | 2026-12-24T10:23:07Z | HTTP 404 (stream not found) |
| RU.TV Kids | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:23Z | no response within 10s |
| Rudaw TV | `VERIFIED_WORKING` | 5 | 200 | 380 ms | 2026-12-24T10:24:14Z | 1080p |
| S4C | `UNAVAILABLE` | 3 | 200 | 344 ms | 2026-12-24T10:26:41Z | variant playlist: HTTP 404 (stream not found) |
| Salira TV | `VERIFIED_WORKING` | 5 | 200 | 938 ms | 2026-12-24T10:24:04Z |  |
| Samara-GIS | `VERIFIED_WORKING` | 5 | 200 | 420 ms | 2026-12-24T10:25:23Z | 1080p |
| Samarra TV | `INVALID_STREAM` | 3 | 200 | 350 ms | 2026-12-24T10:24:15Z | unexpected content type text/html |
| Sansad TV 1 | `VERIFIED_WORKING` | 5 | 200 | 923 ms | 2026-12-24T10:26:23Z | 720p |
| Sansad TV 2 | `VERIFIED_WORKING` | 5 | 200 | 970 ms | 2026-12-24T10:27:04Z | 1080p |
| Savoir media | `VERIFIED_WORKING` | 5 | 200 | 103 ms | 2026-12-24T10:23:19Z |  |
| Señal Colombia | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:15Z | connection error: ConnectError: All connection attempts failed |
| Senato TV | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2026-12-24T10:26:26Z |  |
| Sens TV | `VERIFIED_WORKING` | 5 | 200 | 497 ms | 2026-12-24T10:25:09Z |  |
| ServusTV | `GEO_RESTRICTED` | 2 | 403 | 418 ms | 2026-12-24T10:23:00Z | HTTP 403 for a stream known or hinted to be region-limited |
| SGTV | `UNAVAILABLE` | 2 | 404 | 137 ms | 2026-12-24T10:26:06Z | HTTP 404 (stream not found) |
| Shams TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:00Z | connection error: ConnectError: [SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal err |
| Shams TV | `VERIFIED_WORKING` | 5 | 200 | 289 ms | 2026-12-24T10:24:15Z | 1080p |
| Shandong TV Life Channel | `GEO_RESTRICTED` | 2 | 403 | 4 ms | 2026-12-24T10:23:33Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shandong TV Qilu Channel | `GEO_RESTRICTED` | 2 | 403 | 6 ms | 2026-12-24T10:26:45Z | HTTP 403 for a stream known or hinted to be region-limited |
| Shchyolkovskoe TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:24Z | no response within 10s |
| Shef | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:31Z | connection error: ConnectError: All connection attempts failed |
| Shift TV | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-24T10:24:02Z | 1080p |
| Show Plus TV | `VERIFIED_WORKING` | 5 | 200 | 149 ms | 2026-12-24T10:23:06Z |  |
| Sigma TV | `VERIFIED_WORKING` | 5 | 200 | 557 ms | 2026-12-24T10:23:38Z |  |
| Simon | `VERIFIED_WORKING` | 5 | 200 | 670 ms | 2026-12-24T10:25:53Z | 720p |
| Siping TV | `VERIFIED_WORKING` | 5 | 200 | 843 ms | 2026-12-24T10:26:45Z |  |
| Skoraya pomoshch | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:34Z | connection error: ConnectError: All connection attempts failed |
| Sky News Arabia | `VERIFIED_WORKING` | 5 | 200 | 168 ms | 2026-12-24T10:23:00Z | 1080p |
| Sky News Arabia Vertical | `VERIFIED_WORKING` | 5 | 200 | 123 ms | 2026-12-24T10:23:00Z | 1920p |
| Smash Radio TT | `VERIFIED_WORKING` | 5 | 200 | 130 ms | 2026-12-24T10:25:50Z | 720p |
| SNN TV | `UNAVAILABLE` | 2 | 404 | 672 ms | 2026-12-24T10:24:21Z | HTTP 404 (stream not found) |
| Solo TV | `VERIFIED_WORKING` | 5 | 200 | 271 ms | 2026-12-24T10:23:22Z |  |
| SolTV | `VERIFIED_WORKING` | 5 | 200 | 297 ms | 2026-12-24T10:24:00Z |  |
| Sonovision | `VERIFIED_WORKING` | 5 | 200 | 291 ms | 2026-12-24T10:23:44Z | 614p |
| Sound View Community Media | `VERIFIED_WORKING` | 5 | 200 | 176 ms | 2026-12-24T10:27:32Z | 720p |
| Sports TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:47Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| St Lucie Public Schools | `VERIFIED_WORKING` | 5 | 200 | 281 ms | 2026-12-24T10:26:43Z |  |
| Star Channel International | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:22Z | connection error: ConnectError: All connection attempts failed |
| Stingray Classica | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:19Z | connection error: ConnectError: All connection attempts failed |
| Stingray DJAZZ | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:44Z | connection error: ConnectError: All connection attempts failed |
| Stingray Everything '80s | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:06Z | connection error: ConnectError: All connection attempts failed |
| Stingray Hit List | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:18Z | connection error: ConnectError: All connection attempts failed |
| Stingray Holidayscapes | `VERIFIED_WORKING` | 5 | 200 | 52 ms | 2026-12-24T10:27:24Z | 1080p |
| Stingray Karaoke | `VERIFIED_WORKING` | 5 | 200 | 30 ms | 2026-12-24T10:27:31Z | 720p |
| Stingray Naturescape | `VERIFIED_WORKING` | 5 | 200 | 54 ms | 2026-12-24T10:27:35Z | 1080p |
| Stingray Nothin' But 90s | `VERIFIED_WORKING` | 5 | 200 | 40 ms | 2026-12-24T10:27:37Z | 1080p |
| Stingray Smooth Jazz | `VERIFIED_WORKING` | 5 | 200 | 37 ms | 2026-12-24T10:27:40Z | 1080p |
| Stingray Soul Storm | `VERIFIED_WORKING` | 5 | 200 | 33 ms | 2026-12-24T10:27:43Z | 1080p |
| Stingray The Spa | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:46Z | connection error: ConnectError: All connection attempts failed |
| Stingray Today's K-Pop | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:48Z | connection error: ConnectError: All connection attempts failed |
| STOU Channel | `VERIFIED_WORKING` | 5 | 200 | 1302 ms | 2026-12-24T10:25:39Z | 1080p |
| Streekstad Central | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:57Z | connection error: ConnectError: All connection attempts failed |
| Supermusica TV | `VERIFIED_WORKING` | 5 | 200 | 326 ms | 2026-12-24T10:27:09Z |  |
| Suyai TV | `VERIFIED_WORKING` | 5 | 200 | 539 ms | 2026-12-24T10:26:45Z | 1080p |
| SVT Barn | `GEO_RESTRICTED` | 2 | 403 | 17 ms | 2026-12-24T10:26:37Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT1 | `GEO_RESTRICTED` | 2 | 403 | 20 ms | 2026-12-24T10:27:05Z | HTTP 403 for a stream known or hinted to be region-limited |
| SVT2 | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-24T10:27:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| Swamiji TV American | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:04Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV Australian | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:44Z | connection error: ConnectError: All connection attempts failed |
| Swamiji TV European | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:05Z | connection error: ConnectError: All connection attempts failed |
| SWR Fernsehen Baden-Württemberg | `GEO_RESTRICTED` | 2 | 403 | 316 ms | 2026-12-24T10:26:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| SWR Fernsehen Rheinland-Pfalz | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:19Z | connection error: ConnectError: All connection attempts failed |
| SX3 | `GEO_RESTRICTED` | 2 | 403 | 9 ms | 2026-12-24T10:27:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| T5 Satelital | `VERIFIED_WORKING` | 5 | 200 | 637 ms | 2026-12-24T10:23:03Z |  |
| tagesschau24 | `VERIFIED_WORKING` | 5 | 200 | 317 ms | 2026-12-24T10:26:16Z | 720p |
| Talent TV | `VERIFIED_WORKING` | 5 | 200 | 122 ms | 2026-12-24T10:24:41Z | 480p |
| TAM TV | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2026-12-24T10:26:07Z |  |
| Tarang Music | `VERIFIED_WORKING` | 5 | 200 | 244 ms | 2026-12-24T10:26:49Z | 720p |
| Tarang TV | `VERIFIED_WORKING` | 5 | 200 | 236 ms | 2026-12-24T10:27:10Z | 720p |
| TBCN | `INVALID_STREAM` | 3 | 200 | 160 ms | 2026-12-24T10:26:06Z | manifest: body does not start with #EXTM3U |
| TBS TV | `VERIFIED_WORKING` | 5 | 200 | 1457 ms | 2026-12-24T10:24:35Z | 1080p |
| TDI Radio TV | `VERIFIED_WORKING` | 5 | 200 | 338 ms | 2026-12-24T10:25:11Z | 720p |
| TDM Entertainment | `TIMEOUT` | 2 | – | – | 2026-12-24T10:26:55Z | no response within 10s |
| TDM-Macau Satellite | `TIMEOUT` | 2 | – | – | 2026-12-24T10:28:06Z | no response within 10s |
| TDM Ou Mun | `TIMEOUT` | 2 | – | – | 2026-12-24T10:27:22Z | no response within 10s |
| TDM Sports | `TIMEOUT` | 2 | – | – | 2026-12-24T10:27:43Z | no response within 10s |
| Tele Elx | `VERIFIED_WORKING` | 5 | 200 | 246 ms | 2026-12-24T10:23:53Z |  |
| Tele7ABC HD | `VERIFIED_WORKING` | 5 | 200 | 406 ms | 2026-12-24T10:25:10Z |  |
| Tele7music | `VERIFIED_WORKING` | 5 | 200 | 383 ms | 2026-12-24T10:25:10Z |  |
| Teleceiba | `VERIFIED_WORKING` | 5 | 200 | 147 ms | 2026-12-24T10:24:01Z |  |
| Teledeporte | `GEO_RESTRICTED` | 2 | 403 | 10 ms | 2026-12-24T10:27:38Z | HTTP 403 for a stream known or hinted to be region-limited |
| TeleGohelle | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:58Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telekanal RAI | `VERIFIED_WORKING` | 5 | 200 | 525 ms | 2026-12-24T10:25:53Z |  |
| Telelima | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:00Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Telemadrid | `UNAVAILABLE` | 2 | 400 | 14 ms | 2026-12-24T10:26:21Z | HTTP 400 |
| TeleMia Extra | `VERIFIED_WORKING` | 5 | 200 | 432 ms | 2026-12-24T10:26:49Z |  |
| TeleMia | `VERIFIED_WORKING` | 5 | 200 | 405 ms | 2026-12-24T10:24:24Z |  |
| Telemotril | `UNAVAILABLE` | 2 | 404 | 441 ms | 2026-12-24T10:23:53Z | HTTP 404 (stream not found) |
| Teleromagna | `VERIFIED_WORKING` | 5 | 200 | 721 ms | 2026-12-24T10:24:24Z | 480p |
| Television Caribe | `VERIFIED_WORKING` | 5 | 200 | 49 ms | 2026-12-24T10:26:06Z | 1080p |
| Televizija M | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:07Z | no response within 10s |
| Telewizja Imperium | `VERIFIED_WORKING` | 5 | 200 | 499 ms | 2026-12-24T10:25:02Z | 1080p |
| Tequila Music TV | `VERIFIED_WORKING` | 5 | 200 | 265 ms | 2026-12-24T10:25:10Z |  |
| Tezaur TV | `VERIFIED_WORKING` | 5 | 200 | 402 ms | 2026-12-24T10:24:47Z | 1080p |
| TGCom24 | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:24:24Z | DNS resolution failed for live2-mediaset-it.akamaized.net: [Errno -2] Name or service not  |
| TGRT Haber | `VERIFIED_WORKING` | 5 | 200 | 883 ms | 2026-12-24T10:25:47Z |  |
| Thai Nguyen TV | `VERIFIED_WORKING` | 5 | 200 | 892 ms | 2026-12-24T10:26:08Z |  |
| Thai Parliament Television | `VERIFIED_WORKING` | 5 | 200 | 746 ms | 2026-12-24T10:25:39Z | 1080p |
| The Nest | `VERIFIED_WORKING` | 5 | 200 | 82 ms | 2026-12-24T10:27:07Z | 1080p |
| Thendral TV | `VERIFIED_WORKING` | 5 | 200 | 721 ms | 2026-12-24T10:24:11Z | 576p |
| Tisza TV | `UNAVAILABLE` | 2 | 404 | 438 ms | 2026-12-24T10:24:04Z | HTTP 404 (stream not found) |
| Tito TV | `VERIFIED_WORKING` | 5 | 200 | 341 ms | 2026-12-24T10:23:53Z | 720p |
| TJK TV 2 | `AUTH_REQUIRED` | 2 | 401 | 261 ms | 2026-12-24T10:27:03Z | HTTP 401 (authentication required) |
| TJK TV | `VERIFIED_WORKING` | 5 | 200 | 2155 ms | 2026-12-24T10:25:48Z | 1080p |
| TMA | `VERIFIED_WORKING` | 5 | 200 | 123 ms | 2026-12-24T10:23:59Z |  |
| Today Radio | `VERIFIED_WORKING` | 5 | 200 | 255 ms | 2026-12-24T10:26:52Z | 1080p |
| Top Crime | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-24T10:27:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| Top News | `VERIFIED_WORKING` | 5 | 200 | 180 ms | 2026-12-24T10:25:40Z |  |
| TopEstrada TV | `VERIFIED_WORKING` | 5 | 200 | 207 ms | 2026-12-24T10:24:50Z | 720p |
| TR Sport | `VERIFIED_WORKING` | 5 | 200 | 695 ms | 2026-12-24T10:26:51Z | 480p |
| Trivu | `VERIFIED_WORKING` | 5 | 200 | 269 ms | 2026-12-24T10:25:00Z | 1080p |
| TRT 1 | `UNAVAILABLE` | 4 | 200 | 114 ms | 2026-12-24T10:26:37Z | segment: HTTP 404 (stream not found) |
| TRT 2 | `UNAVAILABLE` | 4 | 200 | 304 ms | 2026-12-24T10:26:39Z | segment: HTTP 404 (stream not found) |
| TRT Arabi | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:39Z | connection error: ConnectError: All connection attempts failed |
| TRT Avaz | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:40Z | connection error: ConnectError: All connection attempts failed |
| TRT Belgesel | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:38Z | connection error: ConnectError: All connection attempts failed |
| TRT Çocuk | `VERIFIED_WORKING` | 5 | 200 | 482 ms | 2026-12-24T10:26:38Z | 1440p |
| TRT EBA İlkokul | `UNAVAILABLE` | 4 | 200 | 927 ms | 2026-12-24T10:26:39Z | segment: HTTP 404 (stream not found) |
| TRT EBA Lise | `UNAVAILABLE` | 4 | 200 | 849 ms | 2026-12-24T10:26:40Z | segment: HTTP 404 (stream not found) |
| TRT EBA Ortaokul | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:40Z | connection error: ConnectError: All connection attempts failed |
| TRT Haber | `VERIFIED_WORKING` | 5 | 200 | 132 ms | 2026-12-24T10:26:37Z | 1440p |
| TRT Kurdî | `VERIFIED_WORKING` | 5 | 200 | 351 ms | 2026-12-24T10:26:41Z | 1440p |
| TRT Müzik | `VERIFIED_WORKING` | 5 | 200 | 383 ms | 2026-12-24T10:26:38Z | 1440p |
| TRT Spor | `GEO_RESTRICTED` | 2 | 403 | 14 ms | 2026-12-24T10:26:39Z | HTTP 403 for a stream known or hinted to be region-limited |
| TRT Türk | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2026-12-24T10:26:41Z | 1440p |
| TRT World | `VERIFIED_WORKING` | 5 | 200 | 142 ms | 2026-12-24T10:26:37Z | 1440p |
| TSV | `UNKNOWN` | 2 | 403 | 387 ms | 2026-12-24T10:24:48Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV 42 | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2026-12-24T10:25:49Z | 480p |
| TV Bozsike Hamburg HD | `VERIFIED_WORKING` | 5 | 200 | 299 ms | 2026-12-24T10:23:43Z |  |
| TV Brasil | `VERIFIED_WORKING` | 5 | 200 | 605 ms | 2026-12-24T10:26:09Z | 720p |
| TV BUAP | `UNKNOWN` | 2 | 403 | 41 ms | 2026-12-24T10:24:51Z | HTTP 403 forbidden (could be regional limits or access control) |
| +TV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:16Z | no response within 10s |
| TV Câmara | `TIMEOUT` | 2 | – | – | 2026-12-24T10:26:10Z | no response within 10s |
| TV Canal Sur | `VERIFIED_WORKING` | 5 | 200 | 290 ms | 2026-12-24T10:23:44Z |  |
| TV Cultura | `VERIFIED_WORKING` | 5 | 200 | 561 ms | 2026-12-24T10:23:15Z | 540p |
| TV Den | `VERIFIED_WORKING` | 5 | 200 | 374 ms | 2026-12-24T10:25:49Z |  |
| TV Jefimija | `VERIFIED_WORKING` | 5 | 200 | 348 ms | 2026-12-24T10:25:12Z | 1080p |
| TV Legislativa | `VERIFIED_WORKING` | 5 | 200 | 370 ms | 2026-12-24T10:23:44Z |  |
| TV Lux | `VERIFIED_WORKING` | 5 | 200 | 310 ms | 2026-12-24T10:25:37Z |  |
| TV Maldives | `UNKNOWN` | 2 | 403 | 662 ms | 2026-12-24T10:24:51Z | HTTP 403 forbidden (could be regional limits or access control) |
| TV Pi Kanal | `VERIFIED_WORKING` | 5 | 200 | 566 ms | 2026-12-24T10:25:12Z |  |
| TV PRO | `UNAVAILABLE` | 2 | 404 | 228 ms | 2026-12-24T10:25:29Z | HTTP 404 (stream not found) |
| TV Rain | `VERIFIED_WORKING` | 5 | 200 | 175 ms | 2026-12-24T10:24:57Z | 1080p |
| TV Senado | `VERIFIED_WORKING` | 5 | 200 | 507 ms | 2026-12-24T10:23:24Z | 720p |
| TV Spravedliva Bulgariya | `VERIFIED_WORKING` | 5 | 200 | 509 ms | 2026-12-24T10:23:08Z |  |
| TV UFOP | `VERIFIED_WORKING` | 5 | 200 | 362 ms | 2026-12-24T10:26:11Z |  |
| TV Universidad | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:23:03Z | connection error: RemoteProtocolError: Server disconnected without sending a response. |
| TV1 | `VERIFIED_WORKING` | 5 | 200 | 330 ms | 2026-12-24T10:25:35Z | 480p |
| TV2000 | `VERIFIED_WORKING` | 5 | 200 | 344 ms | 2026-12-24T10:26:25Z | 1080p |
| TV3 | `GEO_RESTRICTED` | 2 | 403 | 49 ms | 2026-12-24T10:26:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Asia | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-24T10:23:59Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Europe | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-24T10:26:49Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde France Belgium Switzerland Monaco | `GEO_RESTRICTED` | 2 | 403 | 15 ms | 2026-12-24T10:27:09Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Info | `GEO_RESTRICTED` | 2 | 403 | 11 ms | 2026-12-24T10:27:19Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Pacific | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-24T10:27:24Z | HTTP 403 for a stream known or hinted to be region-limited |
| TV5Monde Style | `VERIFIED_WORKING` | 5 | 200 | 239 ms | 2026-12-24T10:27:28Z | 1080p |
| TV7+ | `UNAVAILABLE` | 2 | 404 | 468 ms | 2026-12-24T10:25:53Z | HTTP 404 (stream not found) |
| TVC Benin | `VERIFIED_WORKING` | 5 | 200 | 37 ms | 2026-12-24T10:23:12Z | 720p |
| TVCG 1 | `GEO_RESTRICTED` | 2 | 403 | 293 ms | 2026-12-24T10:26:31Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 2 | `GEO_RESTRICTED` | 2 | 403 | 285 ms | 2026-12-24T10:27:04Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG 3 | `GEO_RESTRICTED` | 2 | 403 | 293 ms | 2026-12-24T10:27:17Z | HTTP 403 for a stream known or hinted to be region-limited |
| TVCG MNE | `VERIFIED_WORKING` | 5 | 200 | 306 ms | 2026-12-24T10:26:31Z | 1080p |
| TVE Internacional America | `VERIFIED_WORKING` | 5 | 200 | 278 ms | 2026-12-24T10:26:46Z |  |
| TVE Internacional Asia-Oceania | `GEO_RESTRICTED` | 4 | 200 | 293 ms | 2026-12-24T10:27:09Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE Internacional Europa-Asia | `UNKNOWN` | 4 | 200 | 607 ms | 2026-12-24T10:27:33Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| TVE Internacional Europe | `GEO_RESTRICTED` | 4 | 200 | 289 ms | 2026-12-24T10:27:20Z | segment: HTTP 403 for a stream known or hinted to be region-limited |
| TVE RS | `VERIFIED_WORKING` | 5 | 200 | 713 ms | 2026-12-24T10:26:13Z | 1080p |
| TVE Star | `VERIFIED_WORKING` | 5 | 200 | 283 ms | 2026-12-24T10:27:25Z |  |
| TVK SMNT | `VERIFIED_WORKING` | 5 | 200 | 372 ms | 2026-12-24T10:25:02Z | 1080p |
| TVK Stella | `TIMEOUT` | 2 | – | – | 2026-12-24T10:25:03Z | no response within 10s |
| TVKU | `UNAVAILABLE` | 2 | 404 | 718 ms | 2026-12-24T10:24:05Z | HTTP 404 (stream not found) |
| TVLatinaSat | `VERIFIED_WORKING` | 5 | 200 | 11 ms | 2026-12-24T10:23:15Z |  |
| TVM Internacional | `VERIFIED_WORKING` | 5 | 200 | 785 ms | 2026-12-24T10:26:53Z |  |
| TVM | `VERIFIED_WORKING` | 5 | 200 | 768 ms | 2026-12-24T10:24:52Z |  |
| TVOMIX | `VERIFIED_WORKING` | 5 | 200 | 386 ms | 2026-12-24T10:26:47Z | 720p |
| TVR 1 | `VERIFIED_WORKING` | 5 | 200 | 192 ms | 2026-12-24T10:26:34Z | 1080p |
| TVR 2 | `VERIFIED_WORKING` | 5 | 200 | 9 ms | 2026-12-24T10:26:34Z | 1080p |
| TVR 3 | `VERIFIED_WORKING` | 5 | 200 | 187 ms | 2026-12-24T10:26:34Z | 1080p |
| TVR Cluj | `VERIFIED_WORKING` | 5 | 200 | 192 ms | 2026-12-24T10:26:36Z | 1080p |
| TVR Craiova | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2026-12-24T10:26:36Z | 1080p |
| TVR Info | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-24T10:26:34Z | 1080p |
| TVR International | `VERIFIED_WORKING` | 5 | 200 | 185 ms | 2026-12-24T10:26:35Z | 1080p |
| TVR Moldova | `VERIFIED_WORKING` | 5 | 200 | 100 ms | 2026-12-24T10:26:31Z | 1080p |
| TVR Târgu-Mureș | `VERIFIED_WORKING` | 5 | 200 | 188 ms | 2026-12-24T10:26:37Z | 1080p |
| TVR Timișoara | `VERIFIED_WORKING` | 5 | 200 | 177 ms | 2026-12-24T10:26:37Z | 1080p |
| TVRI Nasional | `VERIFIED_WORKING` | 5 | 200 | 520 ms | 2026-12-24T10:26:23Z | 1080p |
| TVRI World | `VERIFIED_WORKING` | 5 | 200 | 563 ms | 2026-12-24T10:27:05Z | 1080p |
| Tweede Kamer: Actualiteitenkanaal | `UNKNOWN` | 4 | 200 | 32 ms | 2026-12-24T10:24:57Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Aletta Jacobszaal | `UNKNOWN` | 4 | 200 | 164 ms | 2026-12-24T10:26:53Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Enquetezaal | `UNKNOWN` | 4 | 200 | 126 ms | 2026-12-24T10:27:12Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Groen van Prinstererzaal | `UNKNOWN` | 4 | 200 | 163 ms | 2026-12-24T10:27:21Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Klompezaal | `UNKNOWN` | 4 | 200 | 179 ms | 2026-12-24T10:27:26Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Max van der Stoelzaal | `UNKNOWN` | 4 | 200 | 137 ms | 2026-12-24T10:27:32Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Plenaire zaal | `UNKNOWN` | 4 | 200 | 299 ms | 2026-12-24T10:27:35Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Suze Groenewegzaal | `UNKNOWN` | 4 | 200 | 125 ms | 2026-12-24T10:27:38Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Thorbeckezaal | `UNKNOWN` | 4 | 200 | 125 ms | 2026-12-24T10:27:39Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Tilanuskamer | `UNAVAILABLE` | 1 | – | – | 2026-12-24T10:24:58Z | DNS resolution failed for livestream.tweedekamer.nl: [Errno -3] Temporary failure in name  |
| Tweede Kamer: Troelstrazaal | `UNKNOWN` | 4 | 200 | 126 ms | 2026-12-24T10:27:42Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| Tweede Kamer: Wttewaall van Stoetwegenzaal | `UNKNOWN` | 4 | 200 | 339 ms | 2026-12-24T10:27:44Z | segment: HTTP 403 forbidden (could be regional limits or access control) |
| U Los Lagos TV | `VERIFIED_WORKING` | 5 | 200 | 287 ms | 2026-12-24T10:23:25Z |  |
| Ulytau | `VERIFIED_WORKING` | 5 | 200 | 608 ms | 2026-12-24T10:24:37Z | 720p |
| Uni TV | `UNKNOWN` | 2 | 403 | 45 ms | 2026-12-24T10:24:50Z | HTTP 403 forbidden (could be regional limits or access control) |
| UniNettuno University TV | `VERIFIED_WORKING` | 5 | 200 | 163 ms | 2026-12-24T10:26:28Z | 720p |
| Unison TV | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:24:52Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Univer TV | `VERIFIED_WORKING` | 5 | 200 | 840 ms | 2026-12-24T10:25:35Z | 1080p |
| UNU TV | `VERIFIED_WORKING` | 5 | 200 | 304 ms | 2026-12-24T10:24:48Z | 1080p |
| UTV | `TIMEOUT` | 2 | – | – | 2026-12-24T10:23:45Z | no response within 10s |
| Vantage Classic | `VERIFIED_WORKING` | 5 | 200 | 331 ms | 2026-12-24T10:23:46Z | 1080p |
| Vantage Dance | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-24T10:26:46Z |  |
| Vantage Music | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-24T10:27:09Z |  |
| Vantage Rock | `VERIFIED_WORKING` | 5 | 200 | 312 ms | 2026-12-24T10:27:20Z | 1080p |
| Ventdelnord TV | `VERIFIED_WORKING` | 5 | 200 | 301 ms | 2026-12-24T10:23:54Z |  |
| VH010 Robot Music Television | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:27Z | connection error: ConnectError: All connection attempts failed |
| Vidusdaugavas Televizija | `UNAVAILABLE` | 2 | 404 | 440 ms | 2026-12-24T10:24:44Z | HTTP 404 (stream not found) |
| Visir | `VERIFIED_WORKING` | 5 | 200 | 476 ms | 2026-12-24T10:24:22Z | 1080p |
| Vistaar News | `UNAVAILABLE` | 2 | 404 | 713 ms | 2026-12-24T10:24:12Z | HTTP 404 (stream not found) |
| Vital Drive | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:35Z | connection error: ConnectError: All connection attempts failed |
| Vocea Basarabiei TV | `VERIFIED_WORKING` | 5 | 200 | 430 ms | 2026-12-24T10:24:48Z |  |
| Vouli TV | `VERIFIED_WORKING` | 5 | 200 | 618 ms | 2026-12-24T10:26:22Z | 720p |
| VSCTV | `INVALID_STREAM` | 3 | 200 | 98 ms | 2026-12-24T10:26:06Z | manifest: body does not start with #EXTM3U |
| Wairarapa TV | `VERIFIED_WORKING` | 5 | 200 | 629 ms | 2026-12-24T10:24:58Z |  |
| Wapp | `VERIFIED_WORKING` | 5 | 200 | 371 ms | 2026-12-24T10:23:25Z | 1080p |
| Wayanad Vision | `VERIFIED_WORKING` | 5 | 200 | 321 ms | 2026-12-24T10:24:12Z |  |
| WCOT | `VERIFIED_WORKING` | 5 | 200 | 178 ms | 2026-12-24T10:26:06Z | 1080p |
| WDR Fernsehen | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:18Z | connection error: ConnectError: All connection attempts failed |
| WeatherNation | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:07Z | connection error: ConnectError: [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handsha |
| Whiplash Cinema | `VERIFIED_WORKING` | 5 | 200 | 172 ms | 2026-12-24T10:27:14Z | 720p |
| Whiplash II | `VERIFIED_WORKING` | 5 | 200 | 61 ms | 2026-12-24T10:27:22Z | 1080p |
| Whiplash | `VERIFIED_WORKING` | 5 | 200 | 171 ms | 2026-12-24T10:26:59Z | 720p |
| Window TV | `VERIFIED_WORKING` | 5 | 200 | 176 ms | 2026-12-24T10:27:29Z | 720p |
| World Channel | `VERIFIED_WORKING` | 5 | 200 | 58 ms | 2026-12-24T10:26:42Z | 1080p |
| WOX TV | `INVALID_STREAM` | 3 | 200 | 71 ms | 2026-12-24T10:26:07Z | unexpected content type text/html |
| Yerkir Media | `VERIFIED_WORKING` | 5 | 200 | 228 ms | 2026-12-24T10:23:01Z |  |
| Yle Teema & Fem | `GEO_RESTRICTED` | 2 | 403 | 18 ms | 2026-12-24T10:27:16Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV1 | `GEO_RESTRICTED` | 2 | 403 | 12 ms | 2026-12-24T10:26:21Z | HTTP 403 for a stream known or hinted to be region-limited |
| Yle TV2 | `GEO_RESTRICTED` | 2 | 403 | 13 ms | 2026-12-24T10:27:03Z | HTTP 403 for a stream known or hinted to be region-limited |
| YOL TV | `VERIFIED_WORKING` | 5 | 200 | 339 ms | 2026-12-24T10:23:43Z | 720p |
| YourTime TV | `INVALID_STREAM` | 3 | 200 | 199 ms | 2026-12-24T10:24:22Z | unexpected content type text/html |
| Yuma Channel 72 | `VERIFIED_WORKING` | 5 | 200 | 31 ms | 2026-12-24T10:27:36Z | 1080p |
| Yuma Channel 73 | `VERIFIED_WORKING` | 5 | 200 | 136 ms | 2026-12-24T10:27:39Z | 1080p |
| Z | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:25:53Z | connection error: ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed |
| Zarok TV | `VERIFIED_WORKING` | 5 | 200 | 302 ms | 2026-12-24T10:25:49Z | 1080p |
| ZB Cartoon | `VERIFIED_WORKING` | 5 | 200 | 1031 ms | 2026-12-24T10:24:12Z | 1080p |
| ZB Cinema | `VERIFIED_WORKING` | 5 | 200 | 1073 ms | 2026-12-24T10:26:49Z | 1080p |
| ZB Music | `VERIFIED_WORKING` | 5 | 200 | 1035 ms | 2026-12-24T10:27:13Z | 1080p |
| ZDF | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:17Z | connection error: ConnectError: All connection attempts failed |
| ZDFinfo | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:17Z | connection error: ConnectError: All connection attempts failed |
| ZDFneo | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:26:18Z | connection error: ConnectError: All connection attempts failed |
| ZenLIFE by Stingray | `UNAVAILABLE` | 2 | – | – | 2026-12-24T10:27:50Z | connection error: ConnectError: All connection attempts failed |
| ZFM Zoetermeer TV | `UNAVAILABLE` | 2 | 404 | 310 ms | 2026-12-24T10:24:58Z | HTTP 404 (stream not found) |
| ZillarBarta News | `VERIFIED_WORKING` | 5 | 200 | 1059 ms | 2026-12-24T10:27:28Z | 720p |
| Zitata TV | `VERIFIED_WORKING` | 5 | 200 | 201 ms | 2026-12-24T10:24:51Z |  |

## Changes since the previous run

Compared with the run at 2026-12-24T08:03:15Z (UTC).

| Change | Count |
|---|---:|
| New candidates discovered (not published) | 0 |
| New channels published | 0 |
| Channels updated (metadata or URL) | 0 |
| Duplicates removed | 0 |
| Newly failing | 12 |
| Newly quarantined | 5 |
| Restored (verified again after quarantine) | 13 |
| Removed from publication | 0 |

Published 657 · verified playlist 575 · quarantined 186 · pending authorization 5 · integrity OK. Details: `reports/changes.md`.

Tiers: official 657 (575 verified) · community 4154 verified / 407 untested · free VOD 10807 items.

**Needs attention:**

- 5 channel(s) newly quarantined (failing repeatedly)
