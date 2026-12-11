# Polymarket US discovery 2026-12-11T01:26:48+00:00

463 leagues listed.

| Sport | Slug | Listed | Events | Next 36h | Main lines to record (next 36h) | Unclassified types | Note |
|---|---|---|---|---|---|---|---|
| mlb | mlb | yes | 0 | 0 | 0 | - | candidates: mlb |
| nba | nba | yes | 111 | 6 | 196 | BASKETBALL_PLAYER_REBOUNDS, BASKETBALL_TEAM_TOTAL_POINTS, BASKETBALL_PLAYER_ASSISTS, BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS, BASKETBALL_PLAYER_POINTS, BASKETBALL_TEAM_TOTAL_POINTS_SECOND_HALF, BASKETBALL_TEAM_TOTAL_POINTS_FIRST_HALF, BASKETBALL_PLAYER_BLOCKS, BASKETBALL_PLAYER_THREES, BASKETBALL_GAME_RACE_TO_POINTS, BASKETBALL_PLAYER_STEALS, BASKETBALL_PLAYER_DOUBLE_DOUBLE, BASKETBALL_GAME_WINNING_MARGIN, BASKETBALL_GAME_OVERTIME, BASKETBALL_PLAYER_TRIPLE_DOUBLE |  |
| ncaab | cbb | yes | 529 | 16 | 46 | BASKETBALL_TEAM_TOTAL_POINTS, BASKETBALL_GAME_RACE_TO_POINTS |  |
| nhl | nhl | yes | 37 | 7 | 147 | HOCKEY_TEAM_TOTAL_GOALS, HOCKEY_TEAM_SAVES, HOCKEY_PLAYER_POINTS, HOCKEY_PLAYER_ASSISTS, HOCKEY_PLAYER_GOALS, HOCKEY_GAME_OVERTIME |  |
| nfl | nfl | yes | 32 | 0 | 0 | - |  |
| cs2 | cs2 | yes | 13 | 12 | 54 | ESPORTS_GAME_PLAYER_KILLS_1, ESPORTS_GAME_PLAYER_KILLS_2, ESPORTS_PLAYER_KILLS |  |
| lol | lol | yes | 0 | 0 | 0 | - | candidates: etpl, nbasl, lol, blw, mlc, mlp, cpl, spl, egpl, sclc, kl1, cpbl, swsl, swcl, t20gsl |
| epl | epl | yes | 10 | 0 | 0 | - |  |
| laliga | lal | yes | 10 | 2 | 24 | SOCCER_GAME_EXACT_SCORE, SOCCER_TEAM_TOTAL_GOALS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_FIRST_HALF_EXACT_SCORE, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_GAME_BTTS, SOCCER_PLAYER_GOALS |  |
| bundesliga | bun | yes | 10 | 1 | 12 | SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_TEAM_TOTAL_GOALS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_PLAYER_GOALS, SOCCER_GAME_BTTS |  |
| seriea | sea | yes | 12 | 1 | 12 | SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_PLAYER_GOALS, SOCCER_GAME_BTTS |  |
| ligue1 | lg1 | yes | 9 | 1 | 12 | SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_TOTAL_CORNERS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_PLAYER_GOALS, SOCCER_GAME_BTTS |  |

## Market types seen, with one example each

| Sport | Raw type | Class/segment | Count | Example question | Line | Sides |
|---|---|---|---|---|---|---|
| nba | BASKETBALL_GAME_OVERTIME | OTHER/UNKNOWN | 6 | Will OKC Thunder vs. PHO Suns go to overtime? | 0.5 | astatc-nba-okc-pho-2026-12-10-ot @0.05; astatc-nba-okc-pho-2026-12-10-ot @0.06 |
| nba | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 174 | Will the OKC Thunder reach 90 points before the PHO Suns? | 90 | astatc-nba-okc-pho-2026-12-10-race90-okc (team 27) @0.45; astatc-nba-okc-pho-2026-12-10-ra |
| nba | BASKETBALL_GAME_WINNING_MARGIN | OTHER/UNKNOWN | 60 | Will the OKC Thunder beat the PHO Suns by 11-15 points? |  | astatc-nba-okc-pho-2026-12-10-wm-okc-11-15 @0.01; astatc-nba-okc-pho-2026-12-10-wm-okc-11- |
| nba | BASKETBALL_PLAYER_ASSISTS | OTHER/UNKNOWN | 273 | Will Neemias Queta record at least 2 assists in SA Spurs vs. | 2 | astatc-nba-sa-bos-2026-12-11-ast-neeque-gte2 (team 17) @0.42; astatc-nba-sa-bos-2026-12-11 |
| nba | BASKETBALL_PLAYER_BLOCKS | OTHER/UNKNOWN | 42 | Will Aday Mara record at least 1 blocks in OKC Thunder vs. P | 1 | astatc-nba-okc-pho-2026-12-10-blk-adamar-gte1 (team 27) @0.74; astatc-nba-okc-pho-2026-12- |
| nba | BASKETBALL_PLAYER_DOUBLE_DOUBLE | OTHER/UNKNOWN | 53 | Will Isaiah Hartenstein record a double-double in OKC Thunde |  | astatc-nba-okc-pho-2026-12-10-dd-isahar (team 27) @0.29; astatc-nba-okc-pho-2026-12-10-dd- |
| nba | BASKETBALL_PLAYER_POINTS | OTHER/UNKNOWN | 414 | Will DeMar DeRozan record at least 10 points in DEN Nuggets  | 10 | astatc-nba-den-gs-2026-12-10-pts-demder-gte10 (team 40) @0.49; astatc-nba-den-gs-2026-12-1 |
| nba | BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS | OTHER/UNKNOWN | 362 | Will Oso Ighodaro record at least 5 combined points, rebound | 5 | astatc-nba-okc-pho-2026-12-10-pra-osoigh-gte5 (team 30) @0.83; astatc-nba-okc-pho-2026-12- |
| nba | BASKETBALL_PLAYER_REBOUNDS | OTHER/UNKNOWN | 423 | Will Aday Mara record at least 2 total rebounds in OKC Thund | 2 | astatc-nba-okc-pho-2026-12-10-reb-adamar-gte2 (team 27) @0.91; astatc-nba-okc-pho-2026-12- |
| nba | BASKETBALL_PLAYER_STEALS | OTHER/UNKNOWN | 139 | Will Alex Caruso record at least 1 steals in OKC Thunder vs. | 1 | astatc-nba-okc-pho-2026-12-10-stl-alecar-gte1 (team 27) @0.75; astatc-nba-okc-pho-2026-12- |
| nba | BASKETBALL_PLAYER_THREES | OTHER/UNKNOWN | 345 | Will Collin Gillespie record at least 1 three-point field go | 1 | astatc-nba-okc-pho-2026-12-10-3pm-colgil-gte1 (team 30) @0.89; astatc-nba-okc-pho-2026-12- |
| nba | BASKETBALL_PLAYER_TRIPLE_DOUBLE | OTHER/UNKNOWN | 10 | Will Domantas Sabonis record a triple-double in MIN Timberwo |  | astatc-nba-min-sac-2026-12-10-td-domsab (team 32) @0.02; astatc-nba-min-sac-2026-12-10-td- |
| nba | BASKETBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 114 | Will the OKC Thunder cover -1.5 vs the PHO Suns in the first | -1.5 | asc-nba-okc-pho-2026-12-10-fh-neg-1pt5 (team 27) @0.51; asc-nba-okc-pho-2026-12-10-fh-neg- |
| nba | BASKETBALL_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 102 | Will the first half total in OKC Thunder vs. PHO Suns be mor | 109.5 | tsc-nba-okc-pho-2026-12-10-fh-109pt5 @0.49; tsc-nba-okc-pho-2026-12-10-fh-109pt5 @0.50 |
| nba | BASKETBALL_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 18 | Will the OKC Thunder win the first half vs the PHO Suns? |  | atc-nba-okc-pho-2026-12-10-fh-okc (team 27) @0.52; atc-nba-okc-pho-2026-12-10-fh-okc (team |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_SPREAD | SPREAD/FIRST_QUARTER | 60 | Will the OKC Thunder cover -2.5 vs the PHO Suns in the first | -2.5 | asc-nba-okc-pho-2026-12-10-q1-neg-2pt5 (team 27) @0.42; asc-nba-okc-pho-2026-12-10-q1-neg- |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_TOTAL | TOTAL/FIRST_QUARTER | 78 | Will the first quarter total in OKC Thunder vs. PHO Suns be  | 54.5 | tsc-nba-okc-pho-2026-12-10-q1-54pt5 @0.51; tsc-nba-okc-pho-2026-12-10-q1-54pt5 @0.52 |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_WINNER | WINNER/FIRST_QUARTER | 18 | Will the OKC Thunder win the first quarter vs the PHO Suns? |  | atc-nba-okc-pho-2026-12-10-q1-okc (team 27) @0.50; atc-nba-okc-pho-2026-12-10-q1-okc (team |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_SPREAD | SPREAD/FOURTH_QUARTER | 72 | Will the OKC Thunder cover -2.5 vs the PHO Suns in the fourt | -2.5 | asc-nba-okc-pho-2026-12-10-q4-neg-2pt5 (team 27) @0.33; asc-nba-okc-pho-2026-12-10-q4-neg- |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_TOTAL | TOTAL/FOURTH_QUARTER | 78 | Will the fourth quarter total in OKC Thunder vs. PHO Suns be | 55.5 | tsc-nba-okc-pho-2026-12-10-q4-55pt5 @0.46; tsc-nba-okc-pho-2026-12-10-q4-55pt5 @0.47 |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_WINNER | WINNER/FOURTH_QUARTER | 18 | Will the OKC Thunder win the fourth quarter vs the PHO Suns? |  | atc-nba-okc-pho-2026-12-10-q4-okc (team 27) @0.48; atc-nba-okc-pho-2026-12-10-q4-okc (team |
| nba | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 201 | Will the OKC Thunder cover -3.5 vs the PHO Suns in OKC Thund | -3.5 | asc-nba-okc-pho-2026-12-10-neg-3pt5 (team 27) @0.51; asc-nba-okc-pho-2026-12-10-neg-3pt5 ( |
| nba | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 185 | Will the total in OKC Thunder vs. PHO Suns be more than 222. | 222.5 | tsc-nba-okc-pho-2026-12-10-222pt5 @0.50; tsc-nba-okc-pho-2026-12-10-222pt5 @0.51 |
| nba | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 111 | Who will win in the upcoming basketball event CHI Bulls vs O |  | aec-nba-chi-orl-2026-12-10 (team 37) @0.32; aec-nba-chi-orl-2026-12-10 (team 28) @0.33 |
| nba | BASKETBALL_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 95 | Will the OKC Thunder cover -1.5 vs the PHO Suns in the secon | -1.5 | asc-nba-okc-pho-2026-12-10-sh-neg-1pt5 (team 27) @0.48; asc-nba-okc-pho-2026-12-10-sh-neg- |
| nba | BASKETBALL_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 95 | Will the second half total in OKC Thunder vs. PHO Suns be mo | 114.5 | tsc-nba-okc-pho-2026-12-10-sh-114pt5 @0.46; tsc-nba-okc-pho-2026-12-10-sh-114pt5 @0.51 |
| nba | BASKETBALL_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 18 | Will the OKC Thunder win the second half vs the PHO Suns? |  | atc-nba-okc-pho-2026-12-10-sh-okc (team 27) @0.51; atc-nba-okc-pho-2026-12-10-sh-okc (team |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_SPREAD | SPREAD/SECOND_QUARTER | 72 | Will the OKC Thunder cover -2.5 vs the PHO Suns in the secon | -2.5 | asc-nba-okc-pho-2026-12-10-q2-neg-2pt5 (team 27) @0.41; asc-nba-okc-pho-2026-12-10-q2-neg- |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_TOTAL | TOTAL/SECOND_QUARTER | 78 | Will the second quarter total in OKC Thunder vs. PHO Suns be | 54.5 | tsc-nba-okc-pho-2026-12-10-q2-54pt5 @0.48; tsc-nba-okc-pho-2026-12-10-q2-54pt5 @0.49 |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_WINNER | WINNER/SECOND_QUARTER | 18 | Will the OKC Thunder win the second quarter vs the PHO Suns? |  | atc-nba-okc-pho-2026-12-10-q2-okc (team 27) @0.50; atc-nba-okc-pho-2026-12-10-q2-okc (team |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_SPREAD | SPREAD/THIRD_QUARTER | 72 | Will the OKC Thunder cover -2.5 vs the PHO Suns in the third | -2.5 | asc-nba-okc-pho-2026-12-10-q3-neg-2pt5 (team 27) @0.35; asc-nba-okc-pho-2026-12-10-q3-neg- |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_TOTAL | TOTAL/THIRD_QUARTER | 78 | Will the third quarter total in OKC Thunder vs. PHO Suns be  | 57.5 | tsc-nba-okc-pho-2026-12-10-q3-57pt5 @0.46; tsc-nba-okc-pho-2026-12-10-q3-57pt5 @0.50 |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_WINNER | WINNER/THIRD_QUARTER | 18 | Will the OKC Thunder win the third quarter vs the PHO Suns? |  | atc-nba-okc-pho-2026-12-10-q3-okc (team 27) @0.50; atc-nba-okc-pho-2026-12-10-q3-okc (team |
| nba | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 228 | Will OKC Thunder score more than 93.5 points in OKC Thunder  | 93.5 | tsc-nba-okc-pho-2026-12-10-tt-okc-fg-93pt5 (team 27) @0.93; tsc-nba-okc-pho-2026-12-10-tt- |
| nba | BASKETBALL_TEAM_TOTAL_POINTS_FIRST_HALF | OTHER/UNKNOWN | 132 | Will PHO Suns score more than 42.5 points in the first half  | 42.5 | tsc-nba-okc-pho-2026-12-10-tt-pho-fh-42pt5 (team 30) @0.90; tsc-nba-okc-pho-2026-12-10-tt- |
| nba | BASKETBALL_TEAM_TOTAL_POINTS_SECOND_HALF | OTHER/UNKNOWN | 50 | Will MIN Timberwolves score more than 58.5 points in the sec | 58.5 | tsc-nba-min-sac-2026-12-10-tt-min-sh-58pt5 (team 15) @0.40; tsc-nba-min-sac-2026-12-10-tt- |
| ncaab | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 130 | Will UNC Greensboro reach 50 points before NC State? | 50 | astatc-cbb-ncg-ncst-2026-12-11-race50-ncg (team 1943); astatc-cbb-ncg-ncst-2026-12-11-race |
| ncaab | BASKETBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 10 | Will Cal State Fullerton cover -0.5 vs Idaho State in the fi | -0.5 | asc-cbb-csufl-idhst-2026-12-10-fh-neg-0pt5 (team 1782) @0.46; asc-cbb-csufl-idhst-2026-12- |
| ncaab | BASKETBALL_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 10 | Will the first half total in Cal State Fullerton vs. Idaho S | 78.5 | tsc-cbb-csufl-idhst-2026-12-10-fh-78pt5 @0.49; tsc-cbb-csufl-idhst-2026-12-10-fh-78pt5 @0. |
| ncaab | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 325 | Will Cal State Fullerton cover -1.5 vs Idaho State in Cal St | -1.5 | asc-cbb-csufl-idhst-2026-12-10-neg-1pt5 (team 1782) @0.47; asc-cbb-csufl-idhst-2026-12-10- |
| ncaab | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 339 | Will the total in Cal State Fullerton vs. Idaho State be mor | 166.5 | tsc-cbb-csufl-idhst-2026-12-10-166pt5 @0.50; tsc-cbb-csufl-idhst-2026-12-10-166pt5 @0.51 |
| ncaab | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 529 | Who will win in the upcoming basketball event William & Mary |  | aec-cbb-wm-del-2026-12-10 (team 1784) @0.07; aec-cbb-wm-del-2026-12-10 (team 1792) @0.08 |
| ncaab | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 78 | Will Idaho State score more than 83.5 points in Cal State Fu | 83.5 | tsc-cbb-csufl-idhst-2026-12-10-tt-idhst-fg-83pt5 (team 1731) @0.47; tsc-cbb-csufl-idhst-20 |
| nhl | HOCKEY_GAME_OVERTIME | OTHER/UNKNOWN | 7 | Will the NHL hockey game between Blues and Mammoth on 2026-1 | 0.5 | astatc-nhl-stl-uta-2026-12-10-ot (team 1515) @0.22; astatc-nhl-stl-uta-2026-12-10-ot (team |
| nhl | HOCKEY_PLAYER_ASSISTS | OTHER/UNKNOWN | 118 | Will Cole Hutson record at least 1 assists in WSH vs SEA? | 1 | astatc-nhl-was-sea-2026-12-10-ast-colhut-gte1 (team 1498) @0.49; astatc-nhl-was-sea-2026-1 |
| nhl | HOCKEY_PLAYER_GOALS | OTHER/UNKNOWN | 223 | Will Jimmy Snuggerud record at least 1 goals in STL vs UTA? | 1 | astatc-nhl-stl-uta-2026-12-10-goals-jimsnu-gte1 (team 1503) @0.35; astatc-nhl-stl-uta-2026 |
| nhl | HOCKEY_PLAYER_POINTS | OTHER/UNKNOWN | 144 | Will Jake Neighbours record at least 1 points in STL vs UTA? | 1 | astatc-nhl-stl-uta-2026-12-10-pts-jaknei-gte1 (team 1503) @0.50; astatc-nhl-stl-uta-2026-1 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_SPREAD | SPREAD/FIRST_PERIOD | 14 | Will STL Blues cover +1.5 vs UTA Mammoth in the first period | 1.5 | asc-nhl-stl-uta-2026-12-10-p1-pos-1pt5 (team 1503) @0.86; asc-nhl-stl-uta-2026-12-10-p1-po |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_TOTAL | TOTAL/FIRST_PERIOD | 28 | Will STL vs UTA have more than 1.5 goals in the first period | 1.5 | tsc-nhl-stl-uta-2026-12-10-p1-1pt5 @0.55; tsc-nhl-stl-uta-2026-12-10-p1-1pt5 @0.56 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_WINNER | WINNER/FIRST_PERIOD | 21 | Will UTA Mammoth win the first period of STL vs UTA? |  | atc-nhl-stl-uta-2026-12-10-p1-uta (team 1515) @0.35; atc-nhl-stl-uta-2026-12-10-p1-uta (te |
| nhl | HOCKEY_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 42 | Will the STL Blues cover 1.5 vs the UTA Mammoth in STL vs UT | 1.5 | asc-nhl-stl-uta-2026-12-10-pos-1pt5 (team 1503) @0.63; asc-nhl-stl-uta-2026-12-10-pos-1pt5 |
| nhl | HOCKEY_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 56 | Will the total in STL vs UTA be more than 6.5? | 6.5 | tsc-nhl-stl-uta-2026-12-10-6pt5 @0.48; tsc-nhl-stl-uta-2026-12-10-6pt5 @0.49 |
| nhl | HOCKEY_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 37 | Who will win in the upcoming hockey event ANA Ducks vs MTL C |  | aec-nhl-ana-mon-2026-12-10 (team 1512) @0.21; aec-nhl-ana-mon-2026-12-10 (team 1487) @0.22 |
| nhl | HOCKEY_TEAM_REGULATION_WINNER | WINNER/REGULATION | 21 | Will UTA Mammoth lead after regulation of STL vs UTA? |  | atc-nhl-stl-uta-2026-12-10-reg-uta (team 1515) @0.39; atc-nhl-stl-uta-2026-12-10-reg-uta ( |
| nhl | HOCKEY_TEAM_SAVES | OTHER/UNKNOWN | 25 | Will STL Blues record 23 or more saves in STL vs UTA? | 23 | astatc-nhl-stl-uta-2026-12-10-saves-stl-gte23 (team 1503) @0.63; astatc-nhl-stl-uta-2026-1 |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_SPREAD | SPREAD/SECOND_PERIOD | 14 | Will STL Blues cover +1.5 vs UTA Mammoth in the second perio | 1.5 | asc-nhl-stl-uta-2026-12-10-p2-pos-1pt5 (team 1503) @0.85; asc-nhl-stl-uta-2026-12-10-p2-po |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_TOTAL | TOTAL/SECOND_PERIOD | 28 | Will STL vs UTA have more than 1.5 goals in the second perio | 1.5 | tsc-nhl-stl-uta-2026-12-10-p2-1pt5 @0.60; tsc-nhl-stl-uta-2026-12-10-p2-1pt5 @0.64 |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_WINNER | WINNER/SECOND_PERIOD | 21 | Will UTA Mammoth win the second period of STL vs UTA? |  | atc-nhl-stl-uta-2026-12-10-p2-uta (team 1515) @0.37; atc-nhl-stl-uta-2026-12-10-p2-uta (te |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_SPREAD | SPREAD/THIRD_PERIOD | 14 | Will STL Blues cover +1.5 vs UTA Mammoth in the third period | 1.5 | asc-nhl-stl-uta-2026-12-10-p3-pos-1pt5 (team 1503) @0.80; asc-nhl-stl-uta-2026-12-10-p3-po |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_TOTAL | TOTAL/THIRD_PERIOD | 28 | Will STL vs UTA have more than 2.5 goals in the third period | 2.5 | tsc-nhl-stl-uta-2026-12-10-p3-2pt5 @0.38; tsc-nhl-stl-uta-2026-12-10-p3-2pt5 @0.42 |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_WINNER | WINNER/THIRD_PERIOD | 21 | Will UTA Mammoth win the third period of STL vs UTA? |  | atc-nhl-stl-uta-2026-12-10-p3-uta (team 1515) @0.39; atc-nhl-stl-uta-2026-12-10-p3-uta (te |
| nhl | HOCKEY_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 84 | Will CGY Flames score more than 2.5 goals in CGY vs PHI? | 2.5 | tsc-nhl-cgy-phi-2026-12-11-tt-cgy-2pt5 (team 1507) @0.44; tsc-nhl-cgy-phi-2026-12-11-tt-cg |
| nfl | FOOTBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 32 | Who will win in the upcoming football event Minnesota Viking |  | aec-nfl-min-ne-2026-12-10 (team 68) @0.65; aec-nfl-min-ne-2026-12-10 (team 69) @0.65 |
| cs2 | ESPORTS_GAME_PLAYER_KILLS_1 | OTHER/UNKNOWN | 19 | Will ropz record 16 or more kills in Map 1 of THE ONE vs. Vi | 16 | astatc-cs2-one-vit-2026-12-11-g1-k-ropz-gte16 (team 5165); astatc-cs2-one-vit-2026-12-11-g |
| cs2 | ESPORTS_GAME_PLAYER_KILLS_2 | OTHER/UNKNOWN | 19 | Will apEX record 12 or more kills in Map 2 of THE ONE vs. Vi | 12 | astatc-cs2-one-vit-2026-12-11-g2-k-apex2-gte12 (team 5165); astatc-cs2-one-vit-2026-12-11- |
| cs2 | ESPORTS_MAP_WINNER_1 | WINNER/MAP_1 | 12 | Will LAG Gaming win Map 1 vs Voca? |  | astatc-cs2-lag-voca-2026-12-11-map1 (team 11838) @0.23; astatc-cs2-lag-voca-2026-12-11-map |
| cs2 | ESPORTS_MAP_WINNER_2 | WINNER/MAP_2 | 12 | Will LAG Gaming win Map 2 vs Voca? |  | astatc-cs2-lag-voca-2026-12-11-map2 (team 11838) @0.21; astatc-cs2-lag-voca-2026-12-11-map |
| cs2 | ESPORTS_MATCH_WINNER | WINNER/MATCH | 13 | Who will win in the upcoming esports event ShindeN vs DENDEL |  | aec-cs2-shin-dce-2026-12-10 (team 11821) @0.41; aec-cs2-shin-dce-2026-12-10 (team 22536) @ |
| cs2 | ESPORTS_PLAYER_KILLS | OTHER/UNKNOWN | 19 | Will apEX record 24 or more kills in Maps 1 and 2 of THE ONE | 24 | astatc-cs2-one-vit-2026-12-11-k-apex2-gte24 (team 5165); astatc-cs2-one-vit-2026-12-11-k-a |
| cs2 | ESPORTS_SERIES_MAP_HANDICAP | SPREAD/SERIES | 9 | Will the LAG Gaming cover 1.5 vs the Voca in LAG Gaming vs.  | 1.5 | asc-cs2-lag-voca-2026-12-11-hcap-pos-1pt5 (team 11838) @0.05; asc-cs2-lag-voca-2026-12-11- |
| cs2 | ESPORTS_SERIES_TOTAL_MAPS | TOTAL/SERIES | 9 | Will the total in LAG Gaming vs. Voca be more than 2.5? | 2.5 | tsc-cs2-lag-voca-2026-12-11-tot-2pt5 @0.18; tsc-cs2-lag-voca-2026-12-11-tot-2pt5 @0.52 |
| epl | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 30 | Will Fulham FC win against Brentford FC in the Premier Leagu |  | atc-epl-ful-bre-2026-12-12-ful (team 2711) @0.30; atc-epl-ful-bre-2026-12-12-ful (team 271 |
| laliga | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 2 | Will both teams score in the match between Elche CF and Sevi | 1 | astatc-lal-elc-sev-2026-12-11-btts @0.55; astatc-lal-elc-sev-2026-12-11-btts @0.56 |
| laliga | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 32 | Will ELC vs SEV finish SEV wins 3-1? |  | astatc-lal-elc-sev-2026-12-11-es-1-3 @0.05; astatc-lal-elc-sev-2026-12-11-es-1-3 @0.06 |
| laliga | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 2 | Will both teams score in the first half between Elche CF and | 1 | astatc-lal-elc-sev-2026-12-11-fh-btts @0.19; astatc-lal-elc-sev-2026-12-11-fh-btts @0.20 |
| laliga | SOCCER_GAME_FIRST_HALF_EXACT_SCORE | OTHER/UNKNOWN | 18 | Will ELC vs SEV be ELC wins 2-1 at halftime? |  | astatc-lal-elc-sev-2026-12-11-fh-es-2-1 @0.04; astatc-lal-elc-sev-2026-12-11-fh-es-2-1 |
| laliga | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 6 | Will None be the first to score a goal on 2026-12-11 3:00PM  |  | astatc-lal-elc-sev-2026-12-11-ftts-none @0.02; astatc-lal-elc-sev-2026-12-11-ftts-none @0. |
| laliga | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 2 | Will both teams score in the second half between Elche CF an | 1 | astatc-lal-elc-sev-2026-12-11-sh-btts @0.22; astatc-lal-elc-sev-2026-12-11-sh-btts @0.35 |
| laliga | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 14 | Will LEV vs ALA's corners be above 9.5 on Dec 12, 2026? | 9.5 | astatc-lal-lev-ala-2026-12-12-cor-all-gt9pt5 @0.47; astatc-lal-lev-ala-2026-12-12-cor-all- |
| laliga | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 15 | Will Fernando Nino record at least 1 goals in ELC vs SEV? | 1 | astatc-lal-elc-sev-2026-12-11-g-lalfernin-gte1 (team 3458) @0.02; astatc-lal-elc-sev-2026- |
| laliga | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 8 | Will the Elche CF cover 1.5 vs the Sevilla FC in ELC vs SEV? | 1.5 | asc-lal-elc-sev-2026-12-11-fh-pos-1pt5 (team 3458) @0.88; asc-lal-elc-sev-2026-12-11-fh-po |
| laliga | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 10 | Will the total in ELC vs SEV be more than 1.5? | 1.5 | tsc-lal-elc-sev-2026-12-11-fh-1pt5 @0.30; tsc-lal-elc-sev-2026-12-11-fh-1pt5 @0.33 |
| laliga | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 6 | Will ELC vs SEV be tied at halftime? |  | atc-lal-elc-sev-2026-12-11-fh-draw @0.42; atc-lal-elc-sev-2026-12-11-fh-draw @0.43 |
| laliga | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 8 | Will the Elche CF cover 1.5 vs the Sevilla FC in ELC vs SEV? | 1.5 | asc-lal-elc-sev-2026-12-11-pos-1pt5 (team 3458) @0.74; asc-lal-elc-sev-2026-12-11-pos-1pt5 |
| laliga | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 12 | Will the total in ELC vs SEV be more than 2.5? | 2.5 | tsc-lal-elc-sev-2026-12-11-2pt5 @0.49; tsc-lal-elc-sev-2026-12-11-2pt5 @0.50 |
| laliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 30 | Will Elche CF win against Sevilla FC in the La Liga match sc |  | atc-lal-elc-sev-2026-12-11-elc (team 3458) @0.23; atc-lal-elc-sev-2026-12-11-elc (team 345 |
| laliga | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 8 | Will the Elche CF cover 1.5 vs the Sevilla FC in ELC vs SEV? | 1.5 | asc-lal-elc-sev-2026-12-11-sh-pos-1pt5 (team 3458) @0.42; asc-lal-elc-sev-2026-12-11-sh-po |
| laliga | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 10 | Will the total in ELC vs SEV be more than 1.5? | 1.5 | tsc-lal-elc-sev-2026-12-11-sh-1pt5 @0.37; tsc-lal-elc-sev-2026-12-11-sh-1pt5 @0.51 |
| laliga | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 6 | Will Sevilla FC win the second half against Elche CF? |  | atc-lal-elc-sev-2026-12-11-sh-sev (team 3443) @0.35; atc-lal-elc-sev-2026-12-11-sh-sev (te |
| laliga | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 12 | Will Sevilla FC score more than 1.5 goals in 90 minutes plus | 1.5 | tsc-lal-elc-sev-2026-12-11-ttg-sev-1pt5 (team 3443) @0.46; tsc-lal-elc-sev-2026-12-11-ttg- |
| laliga | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 8 | Will Elche CF score more than 0.5 goals in the first half of | 0.5 | tsc-lal-elc-sev-2026-12-11-ttg-fh-elc-0pt5 (team 3458) @0.01; tsc-lal-elc-sev-2026-12-11-t |
| bundesliga | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the match between Hamburger SV and  | 1 | astatc-bun-hsv-s04-2026-12-11-btts @0.58; astatc-bun-hsv-s04-2026-12-11-btts @0.59 |
| bundesliga | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 16 | Will HSV vs S04 finish S04 wins 2-0? |  | astatc-bun-hsv-s04-2026-12-11-es-0-2 @0.04; astatc-bun-hsv-s04-2026-12-11-es-0-2 @0.05 |
| bundesliga | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the first half between Hamburger SV | 1 | astatc-bun-hsv-s04-2026-12-11-fh-btts @0.22; astatc-bun-hsv-s04-2026-12-11-fh-btts @0.23 |
| bundesliga | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 3 | Will None be the first to score a goal on 2026-12-11 2:30PM  |  | astatc-bun-hsv-s04-2026-12-11-ftts-none @0.04; astatc-bun-hsv-s04-2026-12-11-ftts-none @0. |
| bundesliga | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the second half between Hamburger S | 1 | astatc-bun-hsv-s04-2026-12-11-sh-btts @0.24; astatc-bun-hsv-s04-2026-12-11-sh-btts @0.38 |
| bundesliga | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 7 | Will HSV vs S04's corners be above 9.5 on Dec 11, 2026? | 9.5 | astatc-bun-hsv-s04-2026-12-11-cor-all-gt9pt5 @0.47; astatc-bun-hsv-s04-2026-12-11-cor-all- |
| bundesliga | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 3 | Will Kenan Karaman record at least 1 goals in HSV vs S04? | 1 | astatc-bun-hsv-s04-2026-12-11-g-bunkenkar-gte1 (team 5711) @0.02; astatc-bun-hsv-s04-2026- |
| bundesliga | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 4 | Will the Hamburger SV cover -1.5 vs the FC Schalke 04 in HSV | -1.5 | asc-bun-hsv-s04-2026-12-11-fh-neg-1pt5 (team 3410) @0.08; asc-bun-hsv-s04-2026-12-11-fh-ne |
| bundesliga | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 5 | Will the total in HSV vs S04 be more than 1.5? | 1.5 | tsc-bun-hsv-s04-2026-12-11-fh-1pt5 @0.35; tsc-bun-hsv-s04-2026-12-11-fh-1pt5 @0.37 |
| bundesliga | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 3 | Will HSV vs S04 be tied at halftime? |  | atc-bun-hsv-s04-2026-12-11-fh-draw @0.41; atc-bun-hsv-s04-2026-12-11-fh-draw @0.42 |
| bundesliga | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 4 | Will the Hamburger SV cover -1.5 vs the FC Schalke 04 in HSV | -1.5 | asc-bun-hsv-s04-2026-12-11-neg-1pt5 (team 3410) @0.20; asc-bun-hsv-s04-2026-12-11-neg-1pt5 |
| bundesliga | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 6 | Will the total in HSV vs S04 be more than 2.5? | 2.5 | tsc-bun-hsv-s04-2026-12-11-2pt5 @0.54; tsc-bun-hsv-s04-2026-12-11-2pt5 @0.55 |
| bundesliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 30 | Will Hamburger SV win against FC Schalke 04 in the Bundeslig |  | atc-bun-hsv-s04-2026-12-11-hsv (team 3410) @0.42; atc-bun-hsv-s04-2026-12-11-hsv (team 341 |
| bundesliga | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 4 | Will the Hamburger SV cover 1.5 vs the FC Schalke 04 in HSV  | 1.5 | asc-bun-hsv-s04-2026-12-11-sh-pos-1pt5 (team 3410) @0.52; asc-bun-hsv-s04-2026-12-11-sh-po |
| bundesliga | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 5 | Will the total in HSV vs S04 be more than 1.5? | 1.5 | tsc-bun-hsv-s04-2026-12-11-sh-1pt5 @0.41; tsc-bun-hsv-s04-2026-12-11-sh-1pt5 @0.56 |
| bundesliga | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 3 | Will FC Schalke 04 win the second half against Hamburger SV? |  | atc-bun-hsv-s04-2026-12-11-sh-s04 (team 5711) @0.24; atc-bun-hsv-s04-2026-12-11-sh-s04 (te |
| bundesliga | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 6 | Will Hamburger SV score more than 1.5 goals in 90 minutes pl | 1.5 | tsc-bun-hsv-s04-2026-12-11-ttg-hsv-1pt5 (team 3410) @0.43; tsc-bun-hsv-s04-2026-12-11-ttg- |
| bundesliga | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 4 | Will Hamburger SV score more than 0.5 goals in the first hal | 0.5 | tsc-bun-hsv-s04-2026-12-11-ttg-fh-hsv-0pt5 (team 3410) @0.01; tsc-bun-hsv-s04-2026-12-11-t |
| seriea | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the match between Udinese Calcio an | 1 | astatc-sea-udi-fro-2026-12-11-btts @0.65; astatc-sea-udi-fro-2026-12-11-btts @0.66 |
| seriea | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 16 | Will UDI vs FRO finish FRO wins 3-0? |  | astatc-sea-udi-fro-2026-12-11-es-0-3 @0.03; astatc-sea-udi-fro-2026-12-11-es-0-3 @0.04 |
| seriea | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the first half between Udinese Calc | 1 | astatc-sea-udi-fro-2026-12-11-fh-btts @0.26; astatc-sea-udi-fro-2026-12-11-fh-btts @0.27 |
| seriea | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 3 | Will Udinese Calcio be the first to score a goal on 2026-12- |  | astatc-sea-udi-fro-2026-12-11-ftts-udi (team 3432) @0.40; astatc-sea-udi-fro-2026-12-11-ft |
| seriea | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the second half between Udinese Cal | 1 | astatc-sea-udi-fro-2026-12-11-sh-btts @0.31; astatc-sea-udi-fro-2026-12-11-sh-btts @0.42 |
| seriea | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 7 | Will UDI vs FRO's corners be above 10.5 on Dec 11, 2026? | 10.5 | astatc-sea-udi-fro-2026-12-11-cor-all-gt10pt5 @0.49; astatc-sea-udi-fro-2026-12-11-cor-all |
| seriea | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 6 | Will Giorgi Kvernadze record at least 1 goals in UDI vs FRO? | 1 | astatc-sea-udi-fro-2026-12-11-g-seagiokve-gte1 (team 7140) @0.02; astatc-sea-udi-fro-2026- |
| seriea | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 4 | Will the Udinese Calcio cover 1.5 vs the Frosinone Calcio in | 1.5 | asc-sea-udi-fro-2026-12-11-fh-pos-1pt5 (team 3432) @0.88; asc-sea-udi-fro-2026-12-11-fh-po |
| seriea | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 5 | Will the total in UDI vs FRO be more than 1.5? | 1.5 | tsc-sea-udi-fro-2026-12-11-fh-1pt5 @0.42; tsc-sea-udi-fro-2026-12-11-fh-1pt5 @0.44 |
| seriea | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 3 | Will Frosinone Calcio lead Udinese Calcio at halftime? |  | atc-sea-udi-fro-2026-12-11-fh-fro (team 7140) @0.34; atc-sea-udi-fro-2026-12-11-fh-fro (te |
| seriea | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 4 | Will the Udinese Calcio cover 1.5 vs the Frosinone Calcio in | 1.5 | asc-sea-udi-fro-2026-12-11-pos-1pt5 (team 3432) @0.76; asc-sea-udi-fro-2026-12-11-pos-1pt5 |
| seriea | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 6 | Will the total in UDI vs FRO be more than 3.5? | 3.5 | tsc-sea-udi-fro-2026-12-11-3pt5 @0.41; tsc-sea-udi-fro-2026-12-11-3pt5 @0.42 |
| seriea | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 36 | Will Udinese Calcio win against Frosinone Calcio in the Seri |  | atc-sea-udi-fro-2026-12-11-udi (team 3432) @0.30; atc-sea-udi-fro-2026-12-11-udi (team 343 |
| seriea | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 4 | Will the Udinese Calcio cover 1.5 vs the Frosinone Calcio in | 1.5 | asc-sea-udi-fro-2026-12-11-sh-pos-1pt5 (team 3432) @0.34; asc-sea-udi-fro-2026-12-11-sh-po |
| seriea | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 5 | Will the total in UDI vs FRO be more than 1.5? | 1.5 | tsc-sea-udi-fro-2026-12-11-sh-1pt5 @0.50; tsc-sea-udi-fro-2026-12-11-sh-1pt5 @0.63 |
| seriea | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 3 | Will the second half of UDI vs FRO be a draw? |  | atc-sea-udi-fro-2026-12-11-sh-draw @0.26; atc-sea-udi-fro-2026-12-11-sh-draw @0.36 |
| seriea | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 6 | Will Udinese Calcio score more than 0.5 goals in 90 minutes  | 0.5 | tsc-sea-udi-fro-2026-12-11-ttg-udi-0pt5 (team 3432) @0.76; tsc-sea-udi-fro-2026-12-11-ttg- |
| seriea | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 4 | Will Udinese Calcio score more than 0.5 goals in the first h | 0.5 | tsc-sea-udi-fro-2026-12-11-ttg-fh-udi-0pt5 (team 3432) @0.01; tsc-sea-udi-fro-2026-12-11-t |
| ligue1 | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the match between AJ Auxerre and To | 1 | astatc-lg1-aja-tou-2026-12-11-btts @0.56; astatc-lg1-aja-tou-2026-12-11-btts @0.57 |
| ligue1 | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 16 | Will AJA vs TOU finish Other? |  | astatc-lg1-aja-tou-2026-12-11-es-other @0.29; astatc-lg1-aja-tou-2026-12-11-es-other |
| ligue1 | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the first half between AJ Auxerre a | 1 | astatc-lg1-aja-tou-2026-12-11-fh-btts @0.21; astatc-lg1-aja-tou-2026-12-11-fh-btts @0.22 |
| ligue1 | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 3 | Will AJ Auxerre be the first to score a goal on 2026-12-11 2 |  | astatc-lg1-aja-tou-2026-12-11-ftts-aja (team 25617) @0.32; astatc-lg1-aja-tou-2026-12-11-f |
| ligue1 | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the second half between AJ Auxerre  | 1 | astatc-lg1-aja-tou-2026-12-11-sh-btts @0.24; astatc-lg1-aja-tou-2026-12-11-sh-btts @0.34 |
| ligue1 | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 7 | Will AJA vs TOU's corners be above 9.5 on Dec 11, 2026? | 9.5 | astatc-lg1-aja-tou-2026-12-11-cor-all-gt9pt5 @0.46; astatc-lg1-aja-tou-2026-12-11-cor-all- |
| ligue1 | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 6 | Will Cameron Archer record at least 2 goals in AJA vs TOU? | 2 | astatc-lg1-aja-tou-2026-12-11-g-camarc-gte2 (team 25617) @0.06; astatc-lg1-aja-tou-2026-12 |
| ligue1 | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 4 | Will the AJ Auxerre cover 1.5 vs the Toulouse FC in AJA vs T | 1.5 | asc-lg1-aja-tou-2026-12-11-fh-pos-1pt5 (team 25617) @0.87; asc-lg1-aja-tou-2026-12-11-fh-p |
| ligue1 | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 5 | Will the total in AJA vs TOU be more than 1.5? | 1.5 | tsc-lg1-aja-tou-2026-12-11-fh-1pt5 @0.34; tsc-lg1-aja-tou-2026-12-11-fh-1pt5 @0.37 |
| ligue1 | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 3 | Will Toulouse FC lead AJ Auxerre at halftime? |  | atc-lg1-aja-tou-2026-12-11-fh-tou (team 25611) @0.37; atc-lg1-aja-tou-2026-12-11-fh-tou (t |
| ligue1 | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 4 | Will the AJ Auxerre cover 1.5 vs the Toulouse FC in AJA vs T | 1.5 | asc-lg1-aja-tou-2026-12-11-pos-1pt5 (team 25617) @0.73; asc-lg1-aja-tou-2026-12-11-pos-1pt |
| ligue1 | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 6 | Will the total in AJA vs TOU be more than 2.5? | 2.5 | tsc-lg1-aja-tou-2026-12-11-2pt5 @0.54; tsc-lg1-aja-tou-2026-12-11-2pt5 @0.56 |
| ligue1 | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 27 | Will AJ Auxerre win against Toulouse FC in the Ligue 1 match |  | atc-lg1-aja-tou-2026-12-11-aja (team 25617) @0.22; atc-lg1-aja-tou-2026-12-11-aja (team 25 |
| ligue1 | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 4 | Will the AJ Auxerre cover 1.5 vs the Toulouse FC in AJA vs T | 1.5 | asc-lg1-aja-tou-2026-12-11-sh-pos-1pt5 (team 25617) @0.80; asc-lg1-aja-tou-2026-12-11-sh-p |
| ligue1 | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 5 | Will the total in AJA vs TOU be more than 1.5? | 1.5 | tsc-lg1-aja-tou-2026-12-11-sh-1pt5 @0.42; tsc-lg1-aja-tou-2026-12-11-sh-1pt5 @0.55 |
| ligue1 | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 3 | Will AJ Auxerre win the second half against Toulouse FC? |  | atc-lg1-aja-tou-2026-12-11-sh-aja (team 25617) @0.18; atc-lg1-aja-tou-2026-12-11-sh-aja (t |
| ligue1 | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 6 | Will Toulouse FC score more than 1.5 goals in 90 minutes plu | 1.5 | tsc-lg1-aja-tou-2026-12-11-ttg-tou-1pt5 (team 25611) @0.50; tsc-lg1-aja-tou-2026-12-11-ttg |
| ligue1 | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 4 | Will AJ Auxerre score more than 1.5 goals in the first half  | 1.5 | tsc-lg1-aja-tou-2026-12-11-ttg-fh-aja-1pt5 (team 25617) @0.01; tsc-lg1-aja-tou-2026-12-11- |

## All leagues

| Slug | Name | Operational |
|---|---|---|
| testcr | Test Intl | True |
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
| t20worldcupwcr | Women's T20 World Cup CR | True |
| womessco | Women's Scottish Open | True |
| portclas | Portland Classic | True |
| espnocho | The Ocho | True |
| polyclas | The Polymarket Classic | False |
| t20iwcr | T20 Intl (W) | True |
| swsl | Swiss Super League | True |
| pvl | Parva Liga | True |
| cfac | Chinese FA Cup | True |
| clbf | Club Friendlies | True |
| ykk | Ykkösliiga | True |
| uzb1 | Uzbekistan Superliga | True |
| swe2 | Superettan | True |
| swcl | Challenge League | True |
| uru1 | Primera Uruguay | True |
| lexp | Liga de Expansión MX | True |
| arg2 | Primera Nacional | True |
| odiwcr | ODI Intl (W) | True |
| t20gsl | T20 Global Super League | True |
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
| odicr | ODI (M) | True |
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
| t20icr | T20 Intl (M) | True |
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
| fic | FIFA Intercontinental Cup | True |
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
| heroworl | Hero World Challenge | True |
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
| masttour | Masters Tournament | True |
| aust | Australian Open | True |
| nedbgolf | Nedbank Golf Challenge | True |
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
| glg | Global Lacrosse Games | True |
| glgw | Global Lacrosse Games Women's | True |
