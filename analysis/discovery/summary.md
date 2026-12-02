# Polymarket US discovery 2026-12-02T05:41:51+00:00

460 leagues listed.

| Sport | Slug | Listed | Events | Next 36h | Main lines to record (next 36h) | Unclassified types | Note |
|---|---|---|---|---|---|---|---|
| mlb | mlb | yes | 0 | 0 | 0 | - | candidates: mlb |
| nba | nba | yes | 81 | 11 | 227 | BASKETBALL_GAME_RACE_TO_POINTS, BASKETBALL_GAME_WINNING_MARGIN, BASKETBALL_GAME_OVERTIME, BASKETBALL_PLAYER_REBOUNDS, BASKETBALL_PLAYER_POINTS, BASKETBALL_PLAYER_THREES, BASKETBALL_PLAYER_ASSISTS, BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS, BASKETBALL_PLAYER_STEALS, BASKETBALL_PLAYER_BLOCKS, BASKETBALL_PLAYER_DOUBLE_DOUBLE, BASKETBALL_PLAYER_TRIPLE_DOUBLE |  |
| ncaab | cbb | yes | 581 | 63 | 189 | BASKETBALL_GAME_RACE_TO_POINTS, BASKETBALL_TEAM_TOTAL_POINTS |  |
| nhl | nhl | yes | 39 | 3 | 63 | HOCKEY_TEAM_TOTAL_GOALS, HOCKEY_PLAYER_POINTS, HOCKEY_PLAYER_ASSISTS, HOCKEY_PLAYER_GOALS, HOCKEY_GAME_OVERTIME |  |
| nfl | nfl | yes | 29 | 0 | 0 | - |  |
| cs2 | cs2 | yes | 65 | 44 | 166 | ESPORTS_GAME_PLAYER_KILLS_1, ESPORTS_GAME_PLAYER_KILLS_2, ESPORTS_PLAYER_KILLS |  |
| lol | lol | yes | 0 | 0 | 0 | - | candidates: etpl, nbasl, lol, blw, mlc, mlp, cpl, spl, egpl, sclc, kl1, cpbl, swsl, swcl, rl |
| epl | epl | yes | 19 | 8 | 96 | SOCCER_PLAYER_GOALS, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_BTTS, SOCCER_GAME_EXACT_SCORE, SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_FIRST_HALF_EXACT_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_GAME_SECOND_HALF_FIRST_TEAM_TO_SCORE, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_FIRST_HALF_FIRST_TEAM_TO_SCORE, SOCCER_GAME_FIRST_TEAM_TO_SCORE |  |
| laliga | lal | yes | 13 | 2 | 24 | SOCCER_TEAM_TOTAL_GOALS, SOCCER_PLAYER_GOALS, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_FIRST_HALF_EXACT_SCORE, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_BTTS, SOCCER_GAME_SECOND_HALF_BTTS |  |
| bundesliga | bun | yes | 9 | 0 | 0 | - |  |
| seriea | sea | yes | 10 | 0 | 0 | - |  |
| ligue1 | lg1 | yes | 9 | 0 | 0 | - |  |

## Market types seen, with one example each

| Sport | Raw type | Class/segment | Count | Example question | Line | Sides |
|---|---|---|---|---|---|---|
| nba | BASKETBALL_GAME_OVERTIME | OTHER/UNKNOWN | 11 | Will IND Pacers vs. ATL Hawks go to overtime? | 0.5 | astatc-nba-ind-atl-2026-12-03-ot @0.01; astatc-nba-ind-atl-2026-12-03-ot @0.09 |
| nba | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 319 | Will the MEM Grizzlies reach 40 points before the DET Piston | 40 | atc-nba-mem-det-2026-12-02-race40-mem (team 21) @0.51; atc-nba-mem-det-2026-12-02-race40-m |
| nba | BASKETBALL_GAME_WINNING_MARGIN | OTHER/UNKNOWN | 110 | Will the DET Pistons beat the MEM Grizzlies by 21+ points? |  | atc-nba-mem-det-2026-12-02-wm-det-21p @0.26; atc-nba-mem-det-2026-12-02-wm-det-21p |
| nba | BASKETBALL_PLAYER_ASSISTS | OTHER/UNKNOWN | 172 | Will Dylan Harper record at least 4 assists in TOR Raptors v | 4 | astatc-nba-tor-sa-2026-12-03-ast-dylhar-gte4 (team 33) @0.59; astatc-nba-tor-sa-2026-12-03 |
| nba | BASKETBALL_PLAYER_BLOCKS | OTHER/UNKNOWN | 23 | Will Neemias Queta record at least 1 blocks in CHA Hornets v | 1 | astatc-nba-cha-bos-2026-12-02-blk-neeque-gte1 (team 17) @0.34; astatc-nba-cha-bos-2026-12- |
| nba | BASKETBALL_PLAYER_DOUBLE_DOUBLE | OTHER/UNKNOWN | 39 | Will Jayson Tatum record a double-double in CHA Hornets vs.  |  | astatc-nba-cha-bos-2026-12-02-dd-jaytat (team 17) @0.16; astatc-nba-cha-bos-2026-12-02-dd- |
| nba | BASKETBALL_PLAYER_POINTS | OTHER/UNKNOWN | 265 | Will Naji Marshall record at least 10 points in ORL Magic vs | 10 | astatc-nba-orl-dal-2026-12-02-pts-najmar-gte10 (team 39) @0.38; astatc-nba-orl-dal-2026-12 |
| nba | BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS | OTHER/UNKNOWN | 219 | Will Zion Williamson record at least 30 combined points, reb | 30 | astatc-nba-lal-no-2026-12-02-pra-ziowil-gte30 (team 42) @0.37; astatc-nba-lal-no-2026-12-0 |
| nba | BASKETBALL_PLAYER_REBOUNDS | OTHER/UNKNOWN | 282 | Will Brandon Miller record at least 2 total rebounds in CHA  | 2 | astatc-nba-cha-bos-2026-12-02-reb-bramil-gte2 (team 16) @0.36; astatc-nba-cha-bos-2026-12- |
| nba | BASKETBALL_PLAYER_STEALS | OTHER/UNKNOWN | 78 | Will Paul George record at least 1 steals in CHA Hornets vs. | 1 | astatc-nba-cha-bos-2026-12-02-stl-paugeo-gte1 (team 17) @0.51; astatc-nba-cha-bos-2026-12- |
| nba | BASKETBALL_PLAYER_THREES | OTHER/UNKNOWN | 204 | Will Coby White record at least 1 three-point field goals ma | 1 | astatc-nba-cha-bos-2026-12-02-3pm-cobwhi-gte1 (team 16) @0.72; astatc-nba-cha-bos-2026-12- |
| nba | BASKETBALL_PLAYER_TRIPLE_DOUBLE | OTHER/UNKNOWN | 5 | Will Jayson Tatum record a triple-double in CHA Hornets vs.  |  | astatc-nba-cha-bos-2026-12-02-td-jaytat (team 17) @0.12; astatc-nba-cha-bos-2026-12-02-td- |
| nba | BASKETBALL_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 33 | Will the DET Pistons win the first half vs the MEM Grizzlies |  | atc-nba-mem-det-2026-12-02-fh-det (team 23) @0.58; atc-nba-mem-det-2026-12-02-fh-det (team |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_WINNER | WINNER/FIRST_QUARTER | 33 | Will the DET Pistons win the first quarter vs the MEM Grizzl |  | atc-nba-mem-det-2026-12-02-q1-det (team 23) @0.56; atc-nba-mem-det-2026-12-02-q1-det (team |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_WINNER | WINNER/FOURTH_QUARTER | 33 | Will the fourth quarter of MEM Grizzlies vs. DET Pistons end |  | atc-nba-mem-det-2026-12-02-q4-draw @0.01; atc-nba-mem-det-2026-12-02-q4-draw @0.23 |
| nba | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 303 | Will the MEM Grizzlies cover 7.5 vs the DET Pistons in MEM G | 7.5 | asc-nba-mem-det-2026-12-02-pos-7pt5 (team 21) @0.46; asc-nba-mem-det-2026-12-02-pos-7pt5 ( |
| nba | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 265 | Will the total in MEM Grizzlies vs. DET Pistons be more than | 216.5 | tsc-nba-mem-det-2026-12-02-216pt5 @0.51; tsc-nba-mem-det-2026-12-02-216pt5 @0.53 |
| nba | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 81 | Who will win in the upcoming basketball event MIN Timberwolv |  | aec-nba-min-por-2026-12-01 (team 15) @0.43; aec-nba-min-por-2026-12-01 (team 31) @0.44 |
| nba | BASKETBALL_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 33 | Will the second half of MEM Grizzlies vs. DET Pistons end in |  | atc-nba-mem-det-2026-12-02-sh-draw @0.01; atc-nba-mem-det-2026-12-02-sh-draw @0.14 |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_WINNER | WINNER/SECOND_QUARTER | 33 | Will the second quarter of MEM Grizzlies vs. DET Pistons end |  | atc-nba-mem-det-2026-12-02-q2-draw @0.01; atc-nba-mem-det-2026-12-02-q2-draw @0.10 |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_WINNER | WINNER/THIRD_QUARTER | 33 | Will the third quarter of MEM Grizzlies vs. DET Pistons end  |  | atc-nba-mem-det-2026-12-02-q3-draw @0.01; atc-nba-mem-det-2026-12-02-q3-draw @0.10 |
| ncaab | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 480 | Will UML reach 10 points before Georgetown? | 10 | atc-cbb-maslow-george-2026-12-02-race10-maslow (team 1676) @0.18; atc-cbb-maslow-george-20 |
| ncaab | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 1546 | Will UMBC cover +3.5 vs Army in UMBC vs. Army? | 3.5 | asc-cbb-umbc-army-2026-12-02-pos-3pt5 (team 1678) @0.48; asc-cbb-umbc-army-2026-12-02-pos- |
| ncaab | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 1627 | Will the total in UMBC vs. Army be more than 144.5? | 144.5 | tsc-cbb-umbc-army-2026-12-02-144pt5 @0.48; tsc-cbb-umbc-army-2026-12-02-144pt5 @0.54 |
| ncaab | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 581 | Who will win in the upcoming basketball event UMBC vs Army s |  | aec-cbb-umbc-army-2026-12-02 (team 1678) @0.38; aec-cbb-umbc-army-2026-12-02 (team 1920) @ |
| ncaab | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 354 | Will UMBC score more than 70.5 points in UMBC vs. Army? | 70.5 | tsc-cbb-umbc-army-2026-12-02-tt-umbc-fg-70pt5 (team 1678) @0.36; tsc-cbb-umbc-army-2026-12 |
| nhl | HOCKEY_GAME_OVERTIME | OTHER/UNKNOWN | 3 | Will the NHL hockey game between Lightning and Canadiens on  | 0.5 | astatc-nhl-tb-mon-2026-12-02-ot (team 1487) @0.22; astatc-nhl-tb-mon-2026-12-02-ot (team 1 |
| nhl | HOCKEY_PLAYER_ASSISTS | OTHER/UNKNOWN | 50 | Will Lane Hutson record at least 1 assists in TBL vs MTL? | 1 | astatc-nhl-tb-mon-2026-12-02-ast-lanhut-gte1 (team 1487) @0.35; astatc-nhl-tb-mon-2026-12- |
| nhl | HOCKEY_PLAYER_GOALS | OTHER/UNKNOWN | 110 | Will Jake Guentzel record at least 1 goals in TBL vs MTL? | 1 | astatc-nhl-tb-mon-2026-12-02-goals-jakgue-gte1 (team 1489) @0.35; astatc-nhl-tb-mon-2026-1 |
| nhl | HOCKEY_PLAYER_POINTS | OTHER/UNKNOWN | 73 | Will Lane Hutson record at least 1 points in TBL vs MTL? | 1 | astatc-nhl-tb-mon-2026-12-02-pts-lanhut-gte1 (team 1487) @0.44; astatc-nhl-tb-mon-2026-12- |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_SPREAD | SPREAD/FIRST_PERIOD | 6 | Will TBL Lightning cover -1.5 vs MTL Canadiens in the first  | -1.5 | asc-nhl-tb-mon-2026-12-02-p1-neg-1pt5 (team 1489) @0.17; asc-nhl-tb-mon-2026-12-02-p1-neg- |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_TOTAL | TOTAL/FIRST_PERIOD | 12 | Will TBL vs MTL have more than 1.5 goals in the first period | 1.5 | tsc-nhl-tb-mon-2026-12-02-p1-1pt5 @0.57; tsc-nhl-tb-mon-2026-12-02-p1-1pt5 @0.58 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_WINNER | WINNER/FIRST_PERIOD | 9 | Will MTL Canadiens win the first period of TBL vs MTL? |  | atc-nhl-tb-mon-2026-12-02-p1-mon (team 1487) @0.32; atc-nhl-tb-mon-2026-12-02-p1-mon (team |
| nhl | HOCKEY_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 18 | Will the TBL Lightning cover 1.5 vs the MTL Canadiens in TBL | 1.5 | asc-nhl-tb-mon-2026-12-02-pos-1pt5 (team 1489) @0.68; asc-nhl-tb-mon-2026-12-02-pos-1pt5 ( |
| nhl | HOCKEY_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 24 | Will the total in TBL vs MTL be more than 5.5? | 5.5 | tsc-nhl-tb-mon-2026-12-02-5pt5 @0.53; tsc-nhl-tb-mon-2026-12-02-5pt5 @0.55 |
| nhl | HOCKEY_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 39 | Who will win in the upcoming hockey event MIN Wild vs ANA Du |  | aec-nhl-min-ana-2026-12-01 (team 1506); aec-nhl-min-ana-2026-12-01 (team 1512) @0.99 |
| nhl | HOCKEY_TEAM_REGULATION_WINNER | WINNER/REGULATION | 9 | Will MTL Canadiens lead after regulation of TBL vs MTL? |  | atc-nhl-tb-mon-2026-12-02-reg-mon (team 1487) @0.35; atc-nhl-tb-mon-2026-12-02-reg-mon (te |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_SPREAD | SPREAD/SECOND_PERIOD | 6 | Will TBL Lightning cover -1.5 vs MTL Canadiens in the second | -1.5 | asc-nhl-tb-mon-2026-12-02-p2-neg-1pt5 (team 1489) @0.18; asc-nhl-tb-mon-2026-12-02-p2-neg- |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_TOTAL | TOTAL/SECOND_PERIOD | 12 | Will TBL vs MTL have more than 1.5 goals in the second perio | 1.5 | tsc-nhl-tb-mon-2026-12-02-p2-1pt5 @0.55; tsc-nhl-tb-mon-2026-12-02-p2-1pt5 @0.61 |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_WINNER | WINNER/SECOND_PERIOD | 9 | Will MTL Canadiens win the second period of TBL vs MTL? |  | atc-nhl-tb-mon-2026-12-02-p2-mon (team 1487) @0.39; atc-nhl-tb-mon-2026-12-02-p2-mon (team |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_SPREAD | SPREAD/THIRD_PERIOD | 6 | Will TBL Lightning cover -1.5 vs MTL Canadiens in the third  | -1.5 | asc-nhl-tb-mon-2026-12-02-p3-neg-1pt5 (team 1489) @0.21; asc-nhl-tb-mon-2026-12-02-p3-neg- |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_TOTAL | TOTAL/THIRD_PERIOD | 12 | Will TBL vs MTL have more than 2.5 goals in the third period | 2.5 | tsc-nhl-tb-mon-2026-12-02-p3-2pt5 @0.35; tsc-nhl-tb-mon-2026-12-02-p3-2pt5 @0.40 |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_WINNER | WINNER/THIRD_PERIOD | 9 | Will MTL Canadiens win the third period of TBL vs MTL? |  | atc-nhl-tb-mon-2026-12-02-p3-mon (team 1487) @0.42; atc-nhl-tb-mon-2026-12-02-p3-mon (team |
| nhl | HOCKEY_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 36 | Will MTL Canadiens score more than 0.5 goals in TBL vs MTL? | 0.5 | tsc-nhl-tb-mon-2026-12-02-tt-mon-0pt5 (team 1487) @0.74; tsc-nhl-tb-mon-2026-12-02-tt-mon- |
| nfl | FOOTBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 29 | Who will win in the upcoming football event Kansas City Chie |  | aec-nfl-kc-lar-2026-12-03 (team 63) @0.55; aec-nfl-kc-lar-2026-12-03 (team 64) @0.55 |
| cs2 | ESPORTS_GAME_PLAYER_KILLS_1 | OTHER/UNKNOWN | 59 | Will Dem0N record 16 or more kills in Map 1 of MOUZ vs. FUT  | 16 | astatc-cs2-mouz-fut-2026-12-02-g1-k-dem0n-gte16 (team 5169) @0.49; astatc-cs2-mouz-fut-202 |
| cs2 | ESPORTS_GAME_PLAYER_KILLS_2 | OTHER/UNKNOWN | 59 | Will Jimpphat record 16 or more kills in Map 2 of Aurora Gam | 16 | astatc-cs2-aur-1win-2026-12-02-g2-k-jimpph-gte16 (team 5156) @0.64; astatc-cs2-aur-1win-20 |
| cs2 | ESPORTS_MAP_WINNER_1 | WINNER/MAP_1 | 39 | Will MOUZ win Map 1 vs FUT Esports? |  | astatc-cs2-mouz-fut-2026-12-02-map1 (team 5163) @0.60; astatc-cs2-mouz-fut-2026-12-02-map1 |
| cs2 | ESPORTS_MAP_WINNER_2 | WINNER/MAP_2 | 39 | Will MOUZ win Map 2 vs FUT Esports? |  | astatc-cs2-mouz-fut-2026-12-02-map2 (team 5163) @0.62; astatc-cs2-mouz-fut-2026-12-02-map2 |
| cs2 | ESPORTS_MATCH_WINNER | WINNER/MATCH | 65 | Who will win in the upcoming esports event Team Falcons vs 1 |  | aec-cs2-fal-100t-2026-12-02 (team 5151) @0.72; aec-cs2-fal-100t-2026-12-02 (team 7706) @0. |
| cs2 | ESPORTS_PLAYER_KILLS | OTHER/UNKNOWN | 59 | Will Ksloks record 27 or more kills in Maps 1 and 2 of Legac | 27 | astatc-cs2-lgc-navi-2026-12-02-k-ksloks-gte27 (team 5176) @0.45; astatc-cs2-lgc-navi-2026- |
| cs2 | ESPORTS_SERIES_MAP_HANDICAP | SPREAD/SERIES | 22 | Will the MOUZ cover -1.5 vs the FUT Esports in MOUZ vs. FUT  | -1.5 | asc-cs2-mouz-fut-2026-12-02-hcap-neg-1pt5 (team 5163) @0.37; asc-cs2-mouz-fut-2026-12-02-h |
| cs2 | ESPORTS_SERIES_TOTAL_MAPS | TOTAL/SERIES | 22 | Will the total in MOUZ vs. FUT Esports be more than 2.5? | 2.5 | tsc-cs2-mouz-fut-2026-12-02-tot-2pt5 @0.44; tsc-cs2-mouz-fut-2026-12-02-tot-2pt5 @0.50 |
| epl | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 8 | Will both teams score in the match between Chelsea FC and Cr | 1 | astatc-epl-cfc-cry-2026-12-02-btts @0.60; astatc-epl-cfc-cry-2026-12-02-btts @0.61 |
| epl | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 128 | Will CFC vs CRY finish CRY wins 3-2? |  | atc-epl-cfc-cry-2026-12-02-exact-score-2-3 @0.02; atc-epl-cfc-cry-2026-12-02-exact-score-2 |
| epl | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 8 | Will both teams score in the first half between Chelsea FC a | 1 | astatc-epl-cfc-cry-2026-12-02-fh-btts @0.24; astatc-epl-cfc-cry-2026-12-02-fh-btts @0.26 |
| epl | SOCCER_GAME_FIRST_HALF_EXACT_SCORE | OTHER/UNKNOWN | 72 | Will CFC vs CRY be Draw 1-1 at halftime? |  | atc-epl-cfc-cry-2026-12-02-fh-exact-score-1-1 @0.09; atc-epl-cfc-cry-2026-12-02-fh-exact-s |
| epl | SOCCER_GAME_FIRST_HALF_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 24 | Will Chelsea FC be the first to score a goal in the first ha |  | astatc-epl-cfc-cry-2026-12-02-fh-ftts-cfc (team 2688) @0.99; astatc-epl-cfc-cry-2026-12-02 |
| epl | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 24 | Will Newcastle United FC be the first to score a goal on 202 |  | astatc-epl-new-mnu-2026-12-02-ftts-new (team 2695) @0.50; astatc-epl-new-mnu-2026-12-02-ft |
| epl | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 8 | Will both teams score in the second half between Chelsea FC  | 1 | astatc-epl-cfc-cry-2026-12-02-sh-btts @0.29; astatc-epl-cfc-cry-2026-12-02-sh-btts @0.39 |
| epl | SOCCER_GAME_SECOND_HALF_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 24 | Will None be the first to score a goal in the second half on |  | astatc-epl-cfc-cry-2026-12-02-sh-ftts-none @0.99; astatc-epl-cfc-cry-2026-12-02-sh-ftts-no |
| epl | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 56 | Will HUL vs NOT's corners be above 9.5 on Dec 2, 2026? | 9.5 | astatc-epl-hul-not-2026-12-02-cor-all-gt9pt5 @0.48; astatc-epl-hul-not-2026-12-02-cor-all- |
| epl | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 120 | Will Joao Pedro record at least 3 goals in CFC vs CRY? | 3 | astatc-epl-cfc-cry-2026-12-02-g-epljoaped-gte3 (team 2688) @0.05; astatc-epl-cfc-cry-2026- |
| epl | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 32 | Will the Chelsea FC cover -2.5 vs the Crystal Palace FC in C | -2.5 | asc-epl-cfc-cry-2026-12-02-fh-neg-2pt5 (team 2688) @0.18; asc-epl-cfc-cry-2026-12-02-fh-ne |
| epl | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 40 | Will the total in CFC vs CRY be more than 1.5? | 1.5 | tsc-epl-cfc-cry-2026-12-02-fh-1pt5 @0.42; tsc-epl-cfc-cry-2026-12-02-fh-1pt5 @0.43 |
| epl | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 24 | Will Crystal Palace FC lead Chelsea FC at halftime? |  | atc-epl-cfc-cry-2026-12-02-fh-cry (team 2689) @0.18; atc-epl-cfc-cry-2026-12-02-fh-cry (te |
| epl | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 34 | Will the Chelsea FC cover -1.5 vs the Crystal Palace FC in C | -1.5 | asc-epl-cfc-cry-2026-12-02-neg-1pt5 (team 2688) @0.37; asc-epl-cfc-cry-2026-12-02-neg-1pt5 |
| epl | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 48 | Will the total in CFC vs CRY be more than 3.5? | 3.5 | tsc-epl-cfc-cry-2026-12-02-3pt5 @0.41; tsc-epl-cfc-cry-2026-12-02-3pt5 @0.42 |
| epl | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 57 | Will Chelsea FC win against Crystal Palace FC in the Premier |  | atc-epl-cfc-cry-2026-12-02-cfc (team 2688) @0.61; atc-epl-cfc-cry-2026-12-02-cfc (team 268 |
| epl | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 32 | Will the Chelsea FC cover -1.5 vs the Crystal Palace FC in C | -1.5 | asc-epl-cfc-cry-2026-12-02-sh-neg-1pt5 (team 2688) @0.35; asc-epl-cfc-cry-2026-12-02-sh-ne |
| epl | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 40 | Will the total in CFC vs CRY be more than 1.5? | 1.5 | tsc-epl-cfc-cry-2026-12-02-sh-1pt5 @0.51; tsc-epl-cfc-cry-2026-12-02-sh-1pt5 @0.60 |
| epl | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 24 | Will Chelsea FC win the second half against Crystal Palace F |  | atc-epl-cfc-cry-2026-12-02-sh-cfc (team 2688) @0.43; atc-epl-cfc-cry-2026-12-02-sh-cfc (te |
| epl | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 48 | Will Sunderland AFC score more than 0.5 goals in 90 minutes  | 0.5 | tsc-epl-liv-sun-2026-12-02-ttg-sun-0pt5 (team 2699) @0.50; tsc-epl-liv-sun-2026-12-02-ttg- |
| epl | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 32 | Will Crystal Palace FC score more than 1.5 goals in the firs | 1.5 | tsc-epl-cfc-cry-2026-12-02-ttg-fh-cry-1pt5 (team 2689) @0.35; tsc-epl-cfc-cry-2026-12-02-t |
| laliga | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 2 | Will both teams score in the match between Real Sociedad de  | 1 | astatc-lal-rso-rma-2026-12-02-btts @0.65; astatc-lal-rso-rma-2026-12-02-btts @0.66 |
| laliga | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 32 | Will RSO vs RMA finish RSO wins 1-0? |  | atc-lal-rso-rma-2026-12-02-exact-score-1-0 @0.01; atc-lal-rso-rma-2026-12-02-exact-score-1 |
| laliga | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 2 | Will both teams score in the first half between Real Socieda | 1 | astatc-lal-rso-rma-2026-12-02-fh-btts @0.28; astatc-lal-rso-rma-2026-12-02-fh-btts @0.30 |
| laliga | SOCCER_GAME_FIRST_HALF_EXACT_SCORE | OTHER/UNKNOWN | 18 | Will RSO vs RMA be Draw 1-1 at halftime? |  | atc-lal-rso-rma-2026-12-02-fh-exact-score-1-1 @0.09; atc-lal-rso-rma-2026-12-02-fh-exact-s |
| laliga | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 6 | Will None be the first to score a goal on 2026-12-02 1:00PM  |  | astatc-lal-rso-rma-2026-12-02-ftts-none @0.04; astatc-lal-rso-rma-2026-12-02-ftts-none |
| laliga | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 2 | Will both teams score in the second half between Real Socied | 1 | astatc-lal-rso-rma-2026-12-02-sh-btts @0.33; astatc-lal-rso-rma-2026-12-02-sh-btts @0.41 |
| laliga | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 14 | Will RSO vs RMA's corners be above 10.5 on Dec 2, 2026? | 10.5 | astatc-lal-rso-rma-2026-12-02-cor-all-gt10pt5 @0.47; astatc-lal-rso-rma-2026-12-02-cor-all |
| laliga | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 45 | Will Jude Bellingham record at least 1 goals in RSO vs RMA? | 1 | astatc-lal-rso-rma-2026-12-02-g-laljudbel-gte1 (team 3442) @0.02; astatc-lal-rso-rma-2026- |
| laliga | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 8 | Will the Real Sociedad de Futbol cover 1.5 vs the Real Madri | 1.5 | asc-lal-rso-rma-2026-12-02-fh-pos-1pt5 (team 3452) @0.75; asc-lal-rso-rma-2026-12-02-fh-po |
| laliga | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 10 | Will the total in RSO vs RMA be more than 1.5? | 1.5 | tsc-lal-rso-rma-2026-12-02-fh-1pt5 @0.52; tsc-lal-rso-rma-2026-12-02-fh-1pt5 @0.54 |
| laliga | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 6 | Will Real Sociedad de Futbol lead Real Madrid CF at halftime |  | atc-lal-rso-rma-2026-12-02-fh-rso (team 3452) @0.16; atc-lal-rso-rma-2026-12-02-fh-rso (te |
| laliga | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 8 | Will the Real Sociedad de Futbol cover 1.5 vs the Real Madri | 1.5 | asc-lal-rso-rma-2026-12-02-pos-1pt5 (team 3452) @0.51; asc-lal-rso-rma-2026-12-02-pos-1pt5 |
| laliga | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 12 | Will the total in RSO vs RMA be more than 3.5? | 3.5 | tsc-lal-rso-rma-2026-12-02-3pt5 @0.55; tsc-lal-rso-rma-2026-12-02-3pt5 @0.56 |
| laliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 39 | Will Real Sociedad de Futbol win against Real Madrid CF in t |  | atc-lal-rso-rma-2026-12-02-rso (team 3452) @0.13; atc-lal-rso-rma-2026-12-02-rso (team 345 |
| laliga | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 8 | Will the Real Sociedad de Futbol cover -1.5 vs the Real Madr | -1.5 | asc-lal-rso-rma-2026-12-02-sh-neg-1pt5 (team 3452) @0.01; asc-lal-rso-rma-2026-12-02-sh-ne |
| laliga | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 10 | Will the total in RSO vs RMA be more than 2.5? | 2.5 | tsc-lal-rso-rma-2026-12-02-sh-2pt5 @0.31; tsc-lal-rso-rma-2026-12-02-sh-2pt5 @0.43 |
| laliga | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 6 | Will Real Madrid CF win the second half against Real Socieda |  | atc-lal-rso-rma-2026-12-02-sh-rma (team 3442) @0.51; atc-lal-rso-rma-2026-12-02-sh-rma (te |
| laliga | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 12 | Will Real Madrid CF score more than 1.5 goals in 90 minutes  | 1.5 | tsc-lal-rso-rma-2026-12-02-ttg-rma-1pt5 (team 3442) @0.76; tsc-lal-rso-rma-2026-12-02-ttg- |
| laliga | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 8 | Will Real Madrid CF score more than 1.5 goals in the first h | 1.5 | tsc-lal-rso-rma-2026-12-02-ttg-fh-rma-1pt5 (team 3442) @0.01; tsc-lal-rso-rma-2026-12-02-t |
| bundesliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 27 | Will FC Bayern Munchen win against SC Paderborn 07 in the Bu |  | atc-bun-fcb-scp-2026-12-04-fcb (team 3409) @0.83; atc-bun-fcb-scp-2026-12-04-fcb (team 340 |
| seriea | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 30 | Will Bologna FC 1909 win against AS Roma in the Serie A matc |  | atc-sea-bol-rom-2026-12-04-bol (team 3426) @0.19; atc-sea-bol-rom-2026-12-04-bol (team 342 |
| ligue1 | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 27 | Will Toulouse FC win against Paris Saint-Germain FC in the L |  | atc-lg1-tou-psg-2026-12-04-tou (team 25611) @0.14; atc-lg1-tou-psg-2026-12-04-tou (team 25 |

## All leagues

| Slug | Name | Operational |
|---|---|---|
| etpl | European T20 Premier League | True |
| mlb | MLB | True |
| f1 | Formula 1 | True |
| boxing | Boxing | True |
| poly-open | Polymarket Open | True |
| itfm | ITF Men | True |
| itfw | ITF Women | True |
| fwc | World Cup | True |
| masters | Golf | True |
| cjcupbyr | THE CJ CUP Byron Nelson | True |
| ucl | UCL | True |
| epl | EPL | True |
| nbasl | NBA Summer League | True |
| cbb | CBB | True |
| wnba | WNBA | True |
| uefa | UEFA | True |
| mls | MLS | True |
| cham | TOUR Championship | True |
| cycling | Cycling | True |
| nhl | NHL | True |
| nfl | NFL | True |
| lal | La Liga | True |
| cws | CWS | True |
| bun | Bundesliga | True |
| ufc | UFC | True |
| wcbb | WCBB | True |
| cadi | Cadillac Championship | True |
| lol | League of Legends | True |
| onefmyrtbeac | ONEflight Myrtle Beach Classic | True |
| trui | Truist Championship | True |
| atpcq | ATP Challenger Qualifiers | True |
| ipl | IPL | True |
| rbcheri | RBC Heritage | True |
| flc | Chance Liga | True |
| cs2 | CS2 | True |
| charschw | Charles Schwab Challenge | True |
| cod | Call of Duty | True |
| twc | Worst Cup | True |
| valetexa | Valero Texas Open | True |
| test | Test International | True |
| indy500 | Indy 500 | True |
| pgacham | PGA Championship | True |
| nb1 | Hungarian NB I | True |
| memotour | the Memorial Tournament pres. by Workday | True |
| t20blast | T20 Blast (M) | True |
| mlsas | MLS All-Star Game | True |
| sea | Serie A | True |
| blw | Big League Wiffle Ball | True |
| mlc | Major League Cricket | True |
| valorant | Valorant | True |
| dota2 | Dota 2 | True |
| ncaams | NCAA Men's Soccer | True |
| icaa | ICAA | True |
| rbccana | RBC Canadian Open | True |
| intf | Friendlies | True |
| ittf | ITTF | True |
| ttelite | TT Elite Series | True |
| t20blastw | T20 Blast (W) | True |
| itfme | ITF Mens | True |
| itfwo | ITF Womens | True |
| rockclas | Rocket Classic | True |
| lmx | Liga MX | True |
| us | U.S. Open | True |
| mlp | Major League Pickleball | True |
| t20i | T20 International (M) | True |
| t20iw | T20 International (W) | True |
| kbo | KBO | True |
| 3m | 3M Open | True |
| pdcdarts | Professional Darts Corporation | True |
| ligpor | Liga Portugal | True |
| npb | NPB | True |
| wtt | WTT | True |
| travcham | Travelers Championship | True |
| t20worldcupw | Women's T20 World Cup | True |
| dodgeball | Dodgeball | True |
| cfb | CFB | True |
| cpl | Caribbean Premier League | True |
| spl | Saudi Pro League | True |
| motogp | MotoGP | True |
| corapunt | Corales Puntacana Championship | True |
| fibawcq | FIBA | True |
| usc | UEFA Super Cup | True |
| egpl | Egyptian Premier League | True |
| czechligapro | Czech Liga Pro | True |
| russialigapro | Russia Liga Pro | True |
| genescot | Genesis Scottish Open | True |
| ttcup | TT Cup | True |
| setkacup | Setka Cup | True |
| ttchallenger | Challenger Series | True |
| wincup | Win Cup | True |
| tsl | Süper Lig | True |
| iscocham | ISCO Championship | True |
| misc | Misc | True |
| sclc | Scottish League Cup | True |
| johndeer | John Deere Classic | True |
| ekst | Ekstraklasa | True |
| theopen | The Open | True |
| svnp | PrvaLiga | True |
| atbl | Austrian Bundesliga | True |
| uslc | USL Championship | True |
| alsv | Allsvenskan | True |
| bra | Brasileirão | True |
| brb | Série B | True |
| kl1 | K League 1 | True |
| cpbl | Chinese Professional Baseball League | True |
| els | Eliteserien | True |
| csl | CSL | True |
| nor1 | OBOS-ligaen | True |
| lpa | Liga Argentina | True |
| pl1 | Liga 1 | True |
| slr | SuperLiga | True |
| lco | Liga Colombia | True |
| rpl | RPL | True |
| pdc | Primera Chile | True |
| nls | Niké Liga | True |
| sld | Superliga | True |
| lng | Liga Nacional | True |
| lpc | Liga Promérica | True |
| ecu1 | LigaPro Ecuador | True |
| den1 | Danish 1. Division | True |
| irlp | LOI Premier Division | True |
| irl1 | LOI First Division | True |
| vkl | Veikkausliiga | True |
| dfb | DFB-Pokal | True |
| danigolf | Danish Golf Championship | True |
| cshield | Community Shield | True |
| wsl | WSL | True |
| dflsc | DFL-Supercup | True |
| scp | Scottish Prem | True |
| uel | UEL | True |
| uecl | UECL | True |
| sud | Sudamericana | True |
| auc | Australia Cup | True |
| ofb | ÖFB Cup | True |
| nwsl | NWSL | True |
| uwcl | UWCL | True |
| womessco | Women's Scottish Open | True |
| portclas | Portland Classic | True |
| t20worldcupwcr | Women's T20 World Cup CR | True |
| espnocho | The Ocho | True |
| polyclas | The Polymarket Classic | False |
| swsl | Swiss Super League | True |
| pvl | Parva Liga | True |
| cfac | Chinese FA Cup | True |
| clbf | Club Friendlies | True |
| ykk | Ykkösliiga | True |
| uzb1 | Uzbekistan Superliga | True |
| swe2 | Superettan | True |
| testcr | Test Intl | True |
| swcl | Challenge League | True |
| uru1 | Primera Uruguay | True |
| lexp | Liga de Expansión MX | True |
| arg2 | Primera Nacional | True |
| t20iwcr | T20 Intl (W) | True |
| odiwcr | ODI Intl (W) | True |
| t20icr | T20 Intl (M) | True |
| odicr | ODI (M) | True |
| setkameua | Setka Cup Ukraine Men | True |
| setkamemd | Setka Cup Moldova Men | True |
| setkamecz | Setka Cup Czechia Men | True |
| setkawoua | Setka Cup Ukraine Women | True |
| rl | Rocket League | True |
| ow | Overwatch | True |
| r6 | Rainbow Six Siege | True |
| isl1 | Besta deild | True |
| par2 | Paraguay Segunda | True |
| btla | Botola Pro | True |
| nascar | NASCAR | True |
| t20gsl | T20 Global Super League | True |
| acle | AFC Champions League Elite | True |
| cop | Coppa Italia | True |
| usoc | US Open Cup | True |
| ere | Eredivisie | True |
| lig2 | Ligue 2 | True |
| womes | Women's Open | True |
| cdb | Copa do Brasil | True |
| eflc | EFL Cup | True |
| lgscup | Leagues Cup | True |
| wyndcham | Wyndham Championship | True |
| ncaaws | NCAA Women's Soccer | True |
| bmwcham | BMW Championship | True |
| unitking | United Kingdom Individual | True |
| lpb | Liga Boliviana | True |
| newyorki | New York Individual | True |
| tdc | Trophée des Champions | True |
| lg1 | Ligue 1 | True |
| lib | Copa Libertadores | True |
| eflch | EFL Championship | True |
| lal2 | LaLiga 2 | True |
| srb | Serie B | True |
| tdp | Taça de Portugal | True |
| iplcr | IPL CR | True |
| fedestju | FedEx St. Jude Championship | True |
| prescup | Presidents Cup | True |
| bmwpgach | BMW PGA Championship | True |
| uaepl | UAE Pro League | True |
| euromast | European Masters | True |
| wtadb | WTA Doubles | True |
| fmcham | FM Championship | True |
| atpdb | ATP Doubles | True |
| iris | Irish Open | True |
| britmast | British Masters | True |
| utr | UTR | True |
| bbl | Basketball Bundesliga | True |
| dwcs | Dana White's Contender Series | True |
| indiindi | Indianapolis Individual | True |
| cpkcwome | CPKC Women's Open | True |
| modus | MODUS Super Series | True |
| fibawwc | FIBA Women's World Cup | True |
| baycclas | Baycurrent Classic | True |
| nexocham | Nexo Championship | True |
| county | County Championship | True |
| bankutah | Bank of Utah Championship | True |
| cmpcup | Campeones Cup | True |
| nbl | Australia NBL | True |
| nwarkach | NW Arkansas Championship | True |
| defran | Open de France | True |
| polandmasters | Poland Masters | True |
| liv | LIV Golf | True |
| lpga | LPGA | True |
| dpwt | DP World Tour | True |
| natichil | Nationwide Children's Hospital Championship | True |
| pureinsu | Pure Insurance Championship | True |
| biltcham | Biltmore Championship Asheville | True |
| acb | Spain Liga ACB | True |
| wta | WTA | True |
| atp | ATP | True |
| alfrdunh | Alfred Dunhill Links Championship | True |
| lnbp | LNBP | True |
| bcl | Basketball Champions League | True |
| ahl | AHL | True |
| lnb | France LNB Elite | True |
| eurolg | EuroLeague | True |
| pll | Premier Lacrosse League | True |
| ppa | The Pro Tour of Pickleball | True |
| khl | KHL | True |
| compsolu | Compliance Solutions Championship | True |
| del | DEL | True |
| buiclpga | Buick LPGA Shanghai | True |
| indicham | India Championship | True |
| sascham | SAS Championship | True |
| deespa | Open de Espana | True |
| kornferr | Korn Ferry Tour Championship | True |
| consfury | Constellation Furyk & Friends | True |
| ebattlesefia | eBattles: International A | True |
| ebattlesefib | eBattles: International B | True |
| ebattlesefcwc | eBattles: Club World Cup | True |
| ebattlesefwca | eBattles: World Cup A | True |
| ebattlesefwcb | eBattles: World Cup B | True |
| ebattlesefpl | eBattles: Premier League | True |
| ebattlesefsa | eBattles: Serie A | True |
| vtb | VTB United League | True |
| daviscup | Davis Cup | True |
| lavercup | Laver Cup | True |
| gbl | Greece GBL | True |
| denbl | Denmark Basketligaen | True |
| slnbl | Slovenia Liga OTP banka | True |
| svkbl | Slovakia SBL | True |
| hunbl | Hungary NB I/A | True |
| fra2 | France Elite 2 | True |
| unl | UEFA Nations League | True |
| grcup | Greek Cup | True |
| bsl | Turkey BSL | True |
| lba | Italy LBA Serie A | True |
| lkl | Lithuania LKL | True |
| buttberm | Butterfield Bermuda Championship | True |
| lottcham | LOTTE Championship | True |
| lehivall | Lehigh Valley Classic | True |
| cnl | CONCACAF Nations League | True |
| shl | SHL | True |
| snhl | National League | True |
| cehl | Czech Extraliga | True |
| j1 | J1 League | True |
| j2 | J2 League | True |
| par1 | Paraguay Primera División | True |
| bun2 | 2. Bundesliga | True |
| tff1 | TFF 1. Lig | True |
| bel1 | Belgian Pro League | True |
| fnl | Czech National Football League | True |
| grsl | Super League Greece | True |
| idnsl | Indonesia Super League | True |
| hnl | Croatian HNL | True |
| efl1 | EFL League One | True |
| efl2 | EFL League Two | True |
| engnl | English National League | True |
| thai1 | Thai League 1 | True |
| mysl | Malaysia Super League | True |
| serca | Serie C Girone A | True |
| sercb | Serie C Girone B | True |
| sercc | Serie C Girone C | True |
| brc | Brasileirão Série C | True |
| ligaf | Liga F | True |
| sapl | South African Premiership | True |
| cyp1 | Cyprus First Division | True |
| fbl | Frauen-Bundesliga | True |
| cba | China CBA | True |
| eurocup | EuroCup | True |
| kbl | Korean Basketball League | True |
| bjkcup | Billie Jean King Cup | True |
| jpbl | Japan B.League Premier | True |
| slb | British Super League Basketball | True |
| ita2 | Italian Serie A2 | True |
| autbl | Austrian Superliga | True |
| sixkings | Six Kings Slam | True |
| uslcp | USL Cup | True |
| afcq | Africa Cup of Nations Qualification | True |
| czcup | Czech Cup | True |
| nrl | NRL | True |
| nrlw | NRLW | True |
| superleague | Super League | True |
| urc | United Rugby Championship | True |
| bolcup | Copa Bolivia | True |
| bmwladic | BMW Ladies Championship | True |
| svk2 | Slovak 2. Liga | True |
| prem | PREM Rugby | True |
| top14 | TOP 14 | True |
| liiga | Liiga | True |
| arfa | Torneo Regional Federal Amateur | False |
| urupda | Uruguay Primera Divisional C | False |
| nscup | North of Scotland Cup | False |
| maybcham | Maybank Championship | True |
| vidamexi | VidantaWorld Mexico Open | True |
| asgames | Asian Games Men's Football | True |
| aseanc | ASEAN Cup Challenge Division | True |
| genecham | Genesis Championship | True |
| stifchar | Stifel Charity Classic | True |
| u19f | U19 International Friendlies | True |
| ilaln | Israel Liga Alef North | True |
| ilals | Israel Liga Alef South | True |
| caru20 | Carioca U20 | True |
| mne2 | Montenegro Second League | True |
| nmcup | Norwegian Cup | True |
| wecq | UEFA Women's Europa Cup Qualifying | True |
| norw1 | Norway Women's First Division | True |
| ngnpfl | Nigeria NPFL | True |
| ghpl | Ghana Premier League | True |
| cpreina | Copa de la Reina | True |
| u21eq | UEFA U21 European Championship Qualifying | True |
| svn3e | Slovenia Third League East | True |
| cpafed | Copa Federación | True |
| be1acff | Belgium Nationale 1 ACFF | True |
| be1vv | Belgium Nationale 1 VV | True |
| fawlc | FA Women's League Cup | True |
| minw | Campeonato Mineiro Women | True |
| peu20 | Pernambucano U20 | True |
| gaub | Gaúcho Série B U23 | True |
| ch1cl | Swiss 1. Liga Classic | True |
| cpauy | Copa Uruguay | True |
| slps | Southern League Premier South | True |
| isthp | Isthmian League Premier | True |
| ven2 | Venezuela Segunda División | True |
| cpapy | Copa Paraguay | True |
| gtasc | Guatemala Primera División de Ascenso | True |
| cpach | Copa Chile | True |
| one | ONE Championship | True |
| pfl | Professional Fighters League | True |
| bledisloe | Bledisloe Cup | True |
| uwwcq | UEFA Women's World Cup Qualifying | True |
| powerslap | Power Slap | True |
| aba | Adriatic ABA League | True |
| cznbl | Czech NBL | True |
| koris | Korisliiga | True |
| nba | NBA | True |
| cmegrouc | CME Group Tour Championship | True |
| bsktcua | BSKT Cup | True |
| bsktcin | BSKT Cup International | True |
| lfa | LFA | True |
| rlwc | RLWC | True |
| rsmclas | The RSM Classic | True |
| bskt3x3 | BSKT Cup 3x3 | True |
| acw | Astra Cup Women | True |
| austcham | Austin Championship | True |
| totojapa | Toto Japan Classic | True |
| bkfc | BKFC | True |
| ebattlesebb | eBattles: eBasketball | True |
| worlwide | World Wide Technology Championship | True |
| abudhabc | Abu Dhabi Championship | True |
| ebattlesebbec | eBattles: eBasketball European Conference | True |
| wbbl | WBBL | True |
| bblcr | BBL | True |
| simmbank | Simmons Bank Championship | True |
| majorlo | Major Clubs Limited Over Tournament | True |
| omand50 | Oman D50 | True |
| kcct20 | KCC T20 Summer League | True |
| anni | ANNIKA | True |
| swt20 | Senior Women's T20 Trophy | True |
| pga | PGA Tour | True |
| maharani | Maharani Trophy Women | True |
| rydecup | Ryder Cup | True |
| telangana | TG20 | True |
| nsk | NSK Trophy | True |
| apl | Andhra Premier League | True |
| ppl | Pondicherry Premier League | True |
| dpl | Delhi Premier League | True |
| dplw | Women's Delhi Premier League | True |
| assampl | Assam Premier League | True |
| kcl | Kerala Cricket League | True |
| sherepunjab | Sher-e-Punjab T20 League | True |
| mcat20 | MCA Super Premier T20 | True |
| falcons | Kuwait Falcons T20 | True |
| jpbl2 | Japan B.League One | True |
| itsc | Supercoppa Italiana | True |
| austpgac | Australian PGA Championship | True |
| nedbgolf | Nedbank Golf Challenge | True |
| heroworl | Hero World Challenge | True |
| masttour | Masters Tournament | True |
| smat | SMAT | True |
| maharaja | Maharaja Trophy | True |
| adt10 | Abu Dhabi T10 | True |
| tnpl | TNPL | True |
| kkpl | Kuwait Kerala Premier League | True |
| kplt20 | KPL Indo Nepal T20 | True |
| jclt20 | Japan Cricket League T20 | True |
| jclt10 | Japan Cricket League T10 | True |
| kabulpl | Kabul Premier League | True |
| majort20 | Major Clubs T20 Tournament | True |
| upt20 | UP T20 | True |
| ilt20 | ILT20 | True |
| npl | NPL | True |
| shpageeza | Shpageeza Cricket League | True |
| thait20 | Thailand T20 Super League | True |
| maur | Mauritius Open | True |
| aust | Australian Open | True |
| ausodc | Australia One-Day Cup | True |
| sheffield | Sheffield Shield | True |
| plunket | Plunket Shield | True |
| fordtrophy | Ford Trophy | True |
| hjs | Hallyburton Johnstone Shield Women | True |
| odcupw | One-Day Cup Women | True |
| odcupwl2 | One-Day Cup Women League 2 | True |
| interprov | Inter-Provincial Cup | True |
| t20max | T20 Max | True |
| t20maxw | T20 Max Women | True |
| ecs | European Cricket Series | True |
| germansl | German Super League | True |
| coppat10 | Coppa il Mondo T10 | True |
| topklasse | Topklasse T20 | True |
| grizzlyd1 | Liga Grizzly Division 1 | True |
| grizzlyd2 | Liga Grizzly Division 2 | True |
| csafc | CSA 1st Class Series | True |
| csapro20 | CSA Pro20 Cup | True |
| pro50 | Pro50 Championship | True |
| eswt10 | Eswatini T10 | True |
| mukono | Mukono Super Smash | True |
| bkb | BKB | True |
| dpworlch | DP World Tour Championship | True |
| sa20 | SA20 | True |
| cdr | Copa del Rey | True |
| fac | FA Cup | True |
| cdf | Coupe de France | True |
| t20blastwcr | T20 Blast (W) CR | True |
| hundredw | The Hundred Women | True |
| mlccr | Major League Cricket CR | True |
| cplcr | Caribbean Premier League CR | True |
| t20blastcr | T20 Blast (M) CR | True |
| hundred | The Hundred | True |
| odcup | One-Day Cup | True |
| raf | Real American Freestyle | True |
| nll | National Lacrosse League | True |
| chess | Chess | True |
