# Polymarket US discovery 2026-12-04T16:54:40+00:00

462 leagues listed.

| Sport | Slug | Listed | Events | Next 36h | Main lines to record (next 36h) | Unclassified types | Note |
|---|---|---|---|---|---|---|---|
| mlb | mlb | yes | 0 | 0 | 0 | - | candidates: mlb |
| nba | nba | yes | 81 | 4 | 108 | BASKETBALL_PLAYER_ASSISTS, BASKETBALL_PLAYER_REBOUNDS, BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS, BASKETBALL_PLAYER_POINTS, BASKETBALL_TEAM_TOTAL_POINTS, BASKETBALL_GAME_RACE_TO_POINTS, BASKETBALL_TEAM_TOTAL_POINTS_FIRST_HALF, BASKETBALL_TEAM_TOTAL_POINTS_SECOND_HALF, BASKETBALL_PLAYER_THREES, BASKETBALL_PLAYER_STEALS, BASKETBALL_PLAYER_BLOCKS, BASKETBALL_PLAYER_DOUBLE_DOUBLE, BASKETBALL_GAME_WINNING_MARGIN, BASKETBALL_PLAYER_TRIPLE_DOUBLE, BASKETBALL_GAME_OVERTIME |  |
| ncaab | cbb | yes | 543 | 131 | 213 | BASKETBALL_TEAM_TOTAL_POINTS, BASKETBALL_GAME_RACE_TO_POINTS |  |
| nhl | nhl | yes | 36 | 16 | 336 | HOCKEY_TEAM_TOTAL_GOALS, HOCKEY_PLAYER_POINTS, HOCKEY_PLAYER_ASSISTS, HOCKEY_PLAYER_GOALS, HOCKEY_GAME_OVERTIME |  |
| nfl | nfl | yes | 29 | 0 | 0 | - |  |
| cs2 | cs2 | yes | 56 | 42 | 182 | - |  |
| lol | lol | yes | 0 | 0 | 0 | - | candidates: etpl, nbasl, lol, blw, mlc, mlp, cpl, spl, egpl, sclc, kl1, cpbl, swsl, swcl, rl |
| epl | epl | yes | 13 | 7 | 84 | SOCCER_PLAYER_GOALS, SOCCER_GAME_EXACT_SCORE, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_FIRST_HALF_EXACT_SCORE, SOCCER_GAME_SECOND_HALF_FIRST_TEAM_TO_SCORE, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_FIRST_HALF_FIRST_TEAM_TO_SCORE, SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_GAME_BTTS |  |
| laliga | lal | yes | 14 | 5 | 60 | SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_GAME_FIRST_HALF_EXACT_SCORE, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_BTTS, SOCCER_PLAYER_GOALS |  |
| bundesliga | bun | yes | 14 | 7 | 84 | SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_TOTAL_CORNERS, SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_BTTS, SOCCER_PLAYER_GOALS, SOCCER_GAME_FIRST_HALF_BTTS |  |
| seriea | sea | yes | 12 | 4 | 48 | SOCCER_GAME_EXACT_SCORE, SOCCER_PLAYER_GOALS, SOCCER_TEAM_TOTAL_GOALS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_BTTS |  |
| ligue1 | lg1 | yes | 10 | 6 | 72 | SOCCER_GAME_TOTAL_CORNERS, SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_PLAYER_GOALS, SOCCER_GAME_BTTS, SOCCER_GAME_FIRST_HALF_BTTS |  |

## Market types seen, with one example each

| Sport | Raw type | Class/segment | Count | Example question | Line | Sides |
|---|---|---|---|---|---|---|
| nba | BASKETBALL_GAME_OVERTIME | OTHER/UNKNOWN | 4 | Will PHI 76ers vs. ATL Hawks go to overtime? | 0.5 | astatc-nba-phi-atl-2026-12-04-ot @0.05; astatc-nba-phi-atl-2026-12-04-ot @0.06 |
| nba | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 116 | Will the ATL Hawks reach 110 points before the PHI 76ers? | 110 | atc-nba-phi-atl-2026-12-04-race110-atl (team 25) @0.95; atc-nba-phi-atl-2026-12-04-race110 |
| nba | BASKETBALL_GAME_WINNING_MARGIN | OTHER/UNKNOWN | 40 | Will the ATL Hawks beat the PHI 76ers by 1-5 points? |  | atc-nba-phi-atl-2026-12-04-wm-atl-1-5 @0.15; atc-nba-phi-atl-2026-12-04-wm-atl-1-5 @0.16 |
| nba | BASKETBALL_PLAYER_ASSISTS | OTHER/UNKNOWN | 161 | Will Jalen Johnson record at least 2 assists in PHI 76ers vs | 2 | astatc-nba-phi-atl-2026-12-04-ast-jaljoh-gte2 (team 25) @0.87; astatc-nba-phi-atl-2026-12- |
| nba | BASKETBALL_PLAYER_BLOCKS | OTHER/UNKNOWN | 18 | Will Joel Embiid record at least 1 blocks in PHI 76ers vs. A | 1 | astatc-nba-phi-atl-2026-12-04-blk-joeemb-gte1 (team 29) @0.65; astatc-nba-phi-atl-2026-12- |
| nba | BASKETBALL_PLAYER_DOUBLE_DOUBLE | OTHER/UNKNOWN | 30 | Will Jalen Johnson record a double-double in PHI 76ers vs. A |  | astatc-nba-phi-atl-2026-12-04-dd-jaljoh (team 25) @0.56; astatc-nba-phi-atl-2026-12-04-dd- |
| nba | BASKETBALL_PLAYER_POINTS | OTHER/UNKNOWN | 223 | Will Joel Embiid record at least 10 points in PHI 76ers vs.  | 10 | astatc-nba-phi-atl-2026-12-04-pts-joeemb-gte10 (team 29) @0.97; astatc-nba-phi-atl-2026-12 |
| nba | BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS | OTHER/UNKNOWN | 197 | Will Daniss Jenkins record at least 20 combined points, rebo | 20 | astatc-nba-bos-det-2026-12-05-pra-danjen-gte20 (team 23) @0.34; astatc-nba-bos-det-2026-12 |
| nba | BASKETBALL_PLAYER_REBOUNDS | OTHER/UNKNOWN | 234 | Will Onyeka Okongwu record at least 2 total rebounds in PHI  | 2 | astatc-nba-phi-atl-2026-12-04-reb-onyoko-gte2 (team 25) @0.92; astatc-nba-phi-atl-2026-12- |
| nba | BASKETBALL_PLAYER_STEALS | OTHER/UNKNOWN | 46 | Will VJ Edgecombe record at least 1 steals in PHI 76ers vs.  | 1 | astatc-nba-phi-atl-2026-12-04-stl-vjedg-gte1 (team 29) @0.79; astatc-nba-phi-atl-2026-12-0 |
| nba | BASKETBALL_PLAYER_THREES | OTHER/UNKNOWN | 190 | Will Cooper Flagg record at least 2 three-point field goals  | 2 | astatc-nba-sa-dal-2026-12-04-3pm-coofla-gte2 (team 39) @0.50; astatc-nba-sa-dal-2026-12-04 |
| nba | BASKETBALL_PLAYER_TRIPLE_DOUBLE | OTHER/UNKNOWN | 9 | Will Jalen Johnson record a triple-double in PHI 76ers vs. A |  | astatc-nba-phi-atl-2026-12-04-td-jaljoh (team 25) @0.12; astatc-nba-phi-atl-2026-12-04-td- |
| nba | BASKETBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 38 | Will the PHI 76ers cover -0.5 vs the ATL Hawks in the first  | -0.5 | asc-nba-phi-atl-2026-12-04-fh-neg-0pt5 (team 29) @0.49; asc-nba-phi-atl-2026-12-04-fh-neg- |
| nba | BASKETBALL_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 34 | Will the first half total in PHI 76ers vs. ATL Hawks be more | 115.5 | tsc-nba-phi-atl-2026-12-04-fh-115pt5 @0.53; tsc-nba-phi-atl-2026-12-04-fh-115pt5 @0.54 |
| nba | BASKETBALL_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 12 | Will the PHI 76ers win the first half vs the ATL Hawks? |  | atc-nba-phi-atl-2026-12-04-fh-phi (team 29) @0.48; atc-nba-phi-atl-2026-12-04-fh-phi (team |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_SPREAD | SPREAD/FIRST_QUARTER | 20 | Will the PHI 76ers cover +1.5 vs the ATL Hawks in the first  | 1.5 | asc-nba-phi-atl-2026-12-04-q1-pos-1pt5 (team 29) @0.61; asc-nba-phi-atl-2026-12-04-q1-pos- |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_TOTAL | TOTAL/FIRST_QUARTER | 26 | Will the first quarter total in PHI 76ers vs. ATL Hawks be m | 57.5 | tsc-nba-phi-atl-2026-12-04-q1-57pt5 @0.53; tsc-nba-phi-atl-2026-12-04-q1-57pt5 @0.56 |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_WINNER | WINNER/FIRST_QUARTER | 12 | Will the PHI 76ers win the first quarter vs the ATL Hawks? |  | atc-nba-phi-atl-2026-12-04-q1-phi (team 29) @0.46; atc-nba-phi-atl-2026-12-04-q1-phi (team |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_SPREAD | SPREAD/FOURTH_QUARTER | 24 | Will the PHI 76ers cover -2.5 vs the ATL Hawks in the fourth | -2.5 | asc-nba-phi-atl-2026-12-04-q4-neg-2pt5 (team 29) @0.44; asc-nba-phi-atl-2026-12-04-q4-neg- |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_TOTAL | TOTAL/FOURTH_QUARTER | 26 | Will the fourth quarter total in PHI 76ers vs. ATL Hawks be  | 52.5 | tsc-nba-phi-atl-2026-12-04-q4-52pt5 @0.51; tsc-nba-phi-atl-2026-12-04-q4-52pt5 @0.57 |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_WINNER | WINNER/FOURTH_QUARTER | 12 | Will the ATL Hawks win the fourth quarter vs the PHI 76ers? |  | atc-nba-phi-atl-2026-12-04-q4-atl (team 25) @0.44; atc-nba-phi-atl-2026-12-04-q4-atl (team |
| nba | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 133 | Will the PHI 76ers cover -1.5 vs the ATL Hawks in PHI 76ers  | -1.5 | asc-nba-phi-atl-2026-12-04-neg-1pt5 (team 29) @0.49; asc-nba-phi-atl-2026-12-04-neg-1pt5 ( |
| nba | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 121 | Will the total in PHI 76ers vs. ATL Hawks be more than 226.5 | 226.5 | tsc-nba-phi-atl-2026-12-04-226pt5 @0.51; tsc-nba-phi-atl-2026-12-04-226pt5 @0.52 |
| nba | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 81 | Who will win in the upcoming basketball event PHI 76ers vs A |  | aec-nba-phi-atl-2026-12-04 (team 29) @0.51; aec-nba-phi-atl-2026-12-04 (team 25) @0.52 |
| nba | BASKETBALL_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 38 | Will the PHI 76ers cover -0.5 vs the ATL Hawks in the second | -0.5 | asc-nba-phi-atl-2026-12-04-sh-neg-0pt5 (team 29) @0.42; asc-nba-phi-atl-2026-12-04-sh-neg- |
| nba | BASKETBALL_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 38 | Will the second half total in PHI 76ers vs. ATL Hawks be mor | 127.5 | tsc-nba-phi-atl-2026-12-04-sh-127pt5 @0.01; tsc-nba-phi-atl-2026-12-04-sh-127pt5 @0.31 |
| nba | BASKETBALL_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 12 | Will the PHI 76ers win the second half vs the ATL Hawks? |  | atc-nba-phi-atl-2026-12-04-sh-phi (team 29) @0.45; atc-nba-phi-atl-2026-12-04-sh-phi (team |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_SPREAD | SPREAD/SECOND_QUARTER | 24 | Will the PHI 76ers cover -2.5 vs the ATL Hawks in the second | -2.5 | asc-nba-phi-atl-2026-12-04-q2-neg-2pt5 (team 29) @0.47; asc-nba-phi-atl-2026-12-04-q2-neg- |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_TOTAL | TOTAL/SECOND_QUARTER | 26 | Will the second quarter total in PHI 76ers vs. ATL Hawks be  | 57.5 | tsc-nba-phi-atl-2026-12-04-q2-57pt5 @0.48; tsc-nba-phi-atl-2026-12-04-q2-57pt5 @0.53 |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_WINNER | WINNER/SECOND_QUARTER | 12 | Will the PHI 76ers win the second quarter vs the ATL Hawks? |  | atc-nba-phi-atl-2026-12-04-q2-phi (team 29) @0.45; atc-nba-phi-atl-2026-12-04-q2-phi (team |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_SPREAD | SPREAD/THIRD_QUARTER | 24 | Will the PHI 76ers cover -1.5 vs the ATL Hawks in the third  | -1.5 | asc-nba-phi-atl-2026-12-04-q3-neg-1pt5 (team 29) @0.43; asc-nba-phi-atl-2026-12-04-q3-neg- |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_TOTAL | TOTAL/THIRD_QUARTER | 26 | Will the third quarter total in PHI 76ers vs. ATL Hawks be m | 55.5 | tsc-nba-phi-atl-2026-12-04-q3-55pt5 @0.50; tsc-nba-phi-atl-2026-12-04-q3-55pt5 @0.52 |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_WINNER | WINNER/THIRD_QUARTER | 12 | Will the ATL Hawks win the third quarter vs the PHI 76ers? |  | atc-nba-phi-atl-2026-12-04-q3-atl (team 25) @0.44; atc-nba-phi-atl-2026-12-04-q3-atl (team |
| nba | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 76 | Will ATL Hawks score more than 95.5 points in PHI 76ers vs.  | 95.5 | tsc-nba-phi-atl-2026-12-04-tt-atl-fg-95pt5 (team 25) @0.92; tsc-nba-phi-atl-2026-12-04-tt- |
| nba | BASKETBALL_TEAM_TOTAL_POINTS_FIRST_HALF | OTHER/UNKNOWN | 44 | Will PHI 76ers score more than 58.5 points in the first half | 58.5 | tsc-nba-phi-atl-2026-12-04-tt-phi-fh-58pt5 (team 29) @0.48; tsc-nba-phi-atl-2026-12-04-tt- |
| nba | BASKETBALL_TEAM_TOTAL_POINTS_SECOND_HALF | OTHER/UNKNOWN | 20 | Will PHI 76ers score more than 52.5 points in the second hal | 52.5 | tsc-nba-phi-atl-2026-12-04-tt-phi-sh-52pt5 (team 29) @0.45; tsc-nba-phi-atl-2026-12-04-tt- |
| ncaab | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 790 | Will Lafayette reach 20 points before FDU? | 20 | atc-cbb-lafay-fairdk-2026-12-04-race20-lafay (team 1923) @0.40; atc-cbb-lafay-fairdk-2026- |
| ncaab | BASKETBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 90 | Will Brown cover +1.5 vs Bryant in the first half of Brown v | 1.5 | asc-cbb-brown-bryant-2026-12-04-fh-pos-1pt5 (team 1822) @0.50; asc-cbb-brown-bryant-2026-1 |
| ncaab | BASKETBALL_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 90 | Will the first half total in Brown vs. Bryant be more than 6 | 63.5 | tsc-cbb-brown-bryant-2026-12-04-fh-63pt5 @0.50; tsc-cbb-brown-bryant-2026-12-04-fh-63pt5 @ |
| ncaab | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 583 | Will Brown cover +2.5 vs Bryant in Brown vs. Bryant? | 2.5 | asc-cbb-brown-bryant-2026-12-04-pos-2pt5 (team 1822) @0.52; asc-cbb-brown-bryant-2026-12-0 |
| ncaab | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 614 | Will the total in Brown vs. Bryant be more than 137.5? | 137.5 | tsc-cbb-brown-bryant-2026-12-04-137pt5 @0.48; tsc-cbb-brown-bryant-2026-12-04-137pt5 @0.49 |
| ncaab | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 543 | Who will win in the upcoming basketball event Brown vs Bryan |  | aec-cbb-brown-bryant-2026-12-04 (team 1822) @0.45; aec-cbb-brown-bryant-2026-12-04 (team 1 |
| ncaab | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 102 | Will Bryant score more than 69.5 points in Brown vs. Bryant? | 69.5 | tsc-cbb-brown-bryant-2026-12-04-tt-bryant-fg-69pt5 (team 1888) @0.46; tsc-cbb-brown-bryant |
| nhl | HOCKEY_GAME_OVERTIME | OTHER/UNKNOWN | 16 | Will the NHL hockey game between Sharks and Islanders on 202 | 0.5 | astatc-nhl-sj-nyi-2026-12-04-ot (team 1494) @0.19; astatc-nhl-sj-nyi-2026-12-04-ot (team 1 |
| nhl | HOCKEY_PLAYER_ASSISTS | OTHER/UNKNOWN | 118 | Will Macklin Celebrini record at least 1 assists in SJS vs N | 1 | astatc-nhl-sj-nyi-2026-12-04-ast-maccel-gte1 (team 1510) @0.54; astatc-nhl-sj-nyi-2026-12- |
| nhl | HOCKEY_PLAYER_GOALS | OTHER/UNKNOWN | 151 | Will Cutter Gauthier record at least 1 goals in SEA vs ANA? | 1 | astatc-nhl-sea-ana-2026-12-04-goals-cutgau-gte1 (team 1512) @0.51; astatc-nhl-sea-ana-2026 |
| nhl | HOCKEY_PLAYER_POINTS | OTHER/UNKNOWN | 162 | Will Frank Nazar record at least 1 points in CHI vs STL? | 1 | astatc-nhl-chi-stl-2026-12-04-pts-franaz-gte1 (team 1500) @0.49; astatc-nhl-chi-stl-2026-1 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_SPREAD | SPREAD/FIRST_PERIOD | 32 | Will SJS Sharks cover +1.5 vs NYI Islanders in the first per | 1.5 | asc-nhl-sj-nyi-2026-12-04-p1-pos-1pt5 (team 1510) @0.88; asc-nhl-sj-nyi-2026-12-04-p1-pos- |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_TOTAL | TOTAL/FIRST_PERIOD | 64 | Will SJS vs NYI have more than 1.5 goals in the first period | 1.5 | tsc-nhl-sj-nyi-2026-12-04-p1-1pt5 @0.60; tsc-nhl-sj-nyi-2026-12-04-p1-1pt5 @0.61 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_WINNER | WINNER/FIRST_PERIOD | 48 | Will NYI Islanders win the first period of SJS vs NYI? |  | atc-nhl-sj-nyi-2026-12-04-p1-nyi (team 1494) @0.43; atc-nhl-sj-nyi-2026-12-04-p1-nyi (team |
| nhl | HOCKEY_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 96 | Will the SJS Sharks cover 1.5 vs the NYI Islanders in SJS vs | 1.5 | asc-nhl-sj-nyi-2026-12-04-pos-1pt5 (team 1510) @0.61; asc-nhl-sj-nyi-2026-12-04-pos-1pt5 ( |
| nhl | HOCKEY_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 128 | Will the total in SJS vs NYI be more than 6.5? | 6.5 | tsc-nhl-sj-nyi-2026-12-04-6pt5 @0.51; tsc-nhl-sj-nyi-2026-12-04-6pt5 @0.52 |
| nhl | HOCKEY_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 36 | Who will win in the upcoming hockey event SJS Sharks vs NYI  |  | aec-nhl-sj-nyi-2026-12-04 (team 1510) @0.39; aec-nhl-sj-nyi-2026-12-04 (team 1494) @0.40 |
| nhl | HOCKEY_TEAM_REGULATION_WINNER | WINNER/REGULATION | 48 | Will NYI Islanders lead after regulation of SJS vs NYI? |  | atc-nhl-sj-nyi-2026-12-04-reg-nyi (team 1494) @0.46; atc-nhl-sj-nyi-2026-12-04-reg-nyi (te |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_SPREAD | SPREAD/SECOND_PERIOD | 32 | Will SJS Sharks cover +1.5 vs NYI Islanders in the second pe | 1.5 | asc-nhl-sj-nyi-2026-12-04-p2-pos-1pt5 (team 1510) @0.81; asc-nhl-sj-nyi-2026-12-04-p2-pos- |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_TOTAL | TOTAL/SECOND_PERIOD | 64 | Will SJS vs NYI have more than 2.5 goals in the second perio | 2.5 | tsc-nhl-sj-nyi-2026-12-04-p2-2pt5 @0.40; tsc-nhl-sj-nyi-2026-12-04-p2-2pt5 @0.41 |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_WINNER | WINNER/SECOND_PERIOD | 48 | Will NYI Islanders win the second period of SJS vs NYI? |  | atc-nhl-sj-nyi-2026-12-04-p2-nyi (team 1494) @0.40; atc-nhl-sj-nyi-2026-12-04-p2-nyi (team |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_SPREAD | SPREAD/THIRD_PERIOD | 32 | Will SJS Sharks cover +1.5 vs NYI Islanders in the third per | 1.5 | asc-nhl-sj-nyi-2026-12-04-p3-pos-1pt5 (team 1510) @0.77; asc-nhl-sj-nyi-2026-12-04-p3-pos- |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_TOTAL | TOTAL/THIRD_PERIOD | 64 | Will SJS vs NYI have more than 2.5 goals in the third period | 2.5 | tsc-nhl-sj-nyi-2026-12-04-p3-2pt5 @0.46; tsc-nhl-sj-nyi-2026-12-04-p3-2pt5 @0.47 |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_WINNER | WINNER/THIRD_PERIOD | 48 | Will NYI Islanders win the third period of SJS vs NYI? |  | atc-nhl-sj-nyi-2026-12-04-p3-nyi (team 1494) @0.47; atc-nhl-sj-nyi-2026-12-04-p3-nyi (team |
| nhl | HOCKEY_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 192 | Will NYI Islanders score more than 3.5 goals in SJS vs NYI? | 3.5 | tsc-nhl-sj-nyi-2026-12-04-tt-nyi-3pt5 (team 1494) @0.49; tsc-nhl-sj-nyi-2026-12-04-tt-nyi- |
| nfl | FOOTBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 29 | Who will win in the upcoming football event Washington Comma |  | aec-nfl-was-ten-2026-12-06 (team 79) @0.66; aec-nfl-was-ten-2026-12-06 (team 78) @0.66 |
| cs2 | ESPORTS_MAP_WINNER_1 | WINNER/MAP_1 | 42 | Will Hype Tech win Map 1 vs Johnny Speeds? |  | astatc-cs2-ht-js-2026-12-04-map1 (team 46516) @0.62; astatc-cs2-ht-js-2026-12-04-map1 (tea |
| cs2 | ESPORTS_MAP_WINNER_2 | WINNER/MAP_2 | 42 | Will Hype Tech win Map 2 vs Johnny Speeds? |  | astatc-cs2-ht-js-2026-12-04-map2 (team 46516) @0.63; astatc-cs2-ht-js-2026-12-04-map2 (tea |
| cs2 | ESPORTS_MATCH_WINNER | WINNER/MATCH | 56 | Who will win in the upcoming esports event Infinite vs G2 Ar |  | aec-cs2-inf-g2a-2026-12-04 (team 9979) @0.37; aec-cs2-inf-g2a-2026-12-04 (team 11748) @0.4 |
| cs2 | ESPORTS_SERIES_MAP_HANDICAP | SPREAD/SERIES | 28 | Will the Hype Tech cover -1.5 vs the Johnny Speeds in Hype T | -1.5 | asc-cs2-ht-js-2026-12-04-hcap-neg-1pt5 (team 46516); asc-cs2-ht-js-2026-12-04-hcap-neg-1pt |
| cs2 | ESPORTS_SERIES_TOTAL_MAPS | TOTAL/SERIES | 28 | Will the total in Hype Tech vs. Johnny Speeds be more than 2 | 2.5 | tsc-cs2-ht-js-2026-12-04-tot-2pt5 @0.38; tsc-cs2-ht-js-2026-12-04-tot-2pt5 @0.61 |
| epl | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 7 | Will both teams score in the match between AFC Bournemouth a | 1 | astatc-epl-bor-hul-2026-12-05-btts @0.49; astatc-epl-bor-hul-2026-12-05-btts @0.50 |
| epl | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 112 | Will CFC vs LIV finish LIV wins 3-2? |  | atc-epl-cfc-liv-2026-12-05-exact-score-2-3 @0.04; atc-epl-cfc-liv-2026-12-05-exact-score-2 |
| epl | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 7 | Will both teams score in the first half between Chelsea FC a | 1 | astatc-epl-cfc-liv-2026-12-05-fh-btts @0.26; astatc-epl-cfc-liv-2026-12-05-fh-btts @0.27 |
| epl | SOCCER_GAME_FIRST_HALF_EXACT_SCORE | OTHER/UNKNOWN | 63 | Will CFC vs LIV be CFC wins 2-1 at halftime? |  | atc-epl-cfc-liv-2026-12-05-fh-exact-score-2-1 @0.05; atc-epl-cfc-liv-2026-12-05-fh-exact-s |
| epl | SOCCER_GAME_FIRST_HALF_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 21 | Will Chelsea FC be the first to score a goal in the first ha |  | astatc-epl-cfc-liv-2026-12-05-fh-ftts-cfc (team 2688) @0.97; astatc-epl-cfc-liv-2026-12-05 |
| epl | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 21 | Will Brighton & Hove Albion FC be the first to score a goal  |  | astatc-epl-not-bha-2026-12-05-ftts-bha (team 2708) @0.48; astatc-epl-not-bha-2026-12-05-ft |
| epl | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 7 | Will both teams score in the second half between Chelsea FC  | 1 | astatc-epl-cfc-liv-2026-12-05-sh-btts @0.31; astatc-epl-cfc-liv-2026-12-05-sh-btts @0.40 |
| epl | SOCCER_GAME_SECOND_HALF_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 21 | Will None be the first to score a goal in the second half on |  | astatc-epl-cfc-liv-2026-12-05-sh-ftts-none @0.03; astatc-epl-cfc-liv-2026-12-05-sh-ftts-no |
| epl | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 49 | Will AST vs CRY's corners be above 9.5 on Dec 5, 2026? | 9.5 | astatc-epl-ast-cry-2026-12-05-cor-all-gt9pt5 @0.53; astatc-epl-ast-cry-2026-12-05-cor-all- |
| epl | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 96 | Will Cole Palmer record at least 3 goals in CFC vs LIV? | 3 | astatc-epl-cfc-liv-2026-12-05-g-eplcolpal-gte3 (team 2688) @0.01; astatc-epl-cfc-liv-2026- |
| epl | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 28 | Will the Chelsea FC cover 1.5 vs the Liverpool FC in CFC vs  | 1.5 | asc-epl-cfc-liv-2026-12-05-fh-pos-1pt5 (team 2688) @0.86; asc-epl-cfc-liv-2026-12-05-fh-po |
| epl | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 35 | Will the total in CFC vs LIV be more than 1.5? | 1.5 | tsc-epl-cfc-liv-2026-12-05-fh-1pt5 @0.44; tsc-epl-cfc-liv-2026-12-05-fh-1pt5 @0.45 |
| epl | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 21 | Will Liverpool FC lead Chelsea FC at halftime? |  | atc-epl-cfc-liv-2026-12-05-fh-liv (team 2692) @0.36; atc-epl-cfc-liv-2026-12-05-fh-liv (te |
| epl | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 28 | Will the Chelsea FC cover 1.5 vs the Liverpool FC in CFC vs  | 1.5 | asc-epl-cfc-liv-2026-12-05-pos-1pt5 (team 2688) @0.73; asc-epl-cfc-liv-2026-12-05-pos-1pt5 |
| epl | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 42 | Will the total in CFC vs LIV be more than 3.5? | 3.5 | tsc-epl-cfc-liv-2026-12-05-3pt5 @0.41; tsc-epl-cfc-liv-2026-12-05-3pt5 @0.42 |
| epl | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 39 | Will Chelsea FC win against Liverpool FC in the Premier Leag |  | atc-epl-cfc-liv-2026-12-05-cfc (team 2688) @0.27; atc-epl-cfc-liv-2026-12-05-cfc (team 268 |
| epl | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 28 | Will the Chelsea FC cover 1.5 vs the Liverpool FC in CFC vs  | 1.5 | asc-epl-cfc-liv-2026-12-05-sh-pos-1pt5 (team 2688) @0.04; asc-epl-cfc-liv-2026-12-05-sh-po |
| epl | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 35 | Will the total in CFC vs LIV be more than 1.5? | 1.5 | tsc-epl-cfc-liv-2026-12-05-sh-1pt5 @0.49; tsc-epl-cfc-liv-2026-12-05-sh-1pt5 @0.61 |
| epl | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 21 | Will the second half of CFC vs LIV be a draw? |  | atc-epl-cfc-liv-2026-12-05-sh-draw @0.27; atc-epl-cfc-liv-2026-12-05-sh-draw @0.36 |
| epl | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 42 | Will Liverpool FC score more than 0.5 goals in 90 minutes pl | 0.5 | tsc-epl-cfc-liv-2026-12-05-ttg-liv-0pt5 (team 2692) @0.83; tsc-epl-cfc-liv-2026-12-05-ttg- |
| epl | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 28 | Will Chelsea FC score more than 0.5 goals in the first half  | 0.5 | tsc-epl-cfc-liv-2026-12-05-ttg-fh-cfc-0pt5 (team 2688) @0.49; tsc-epl-cfc-liv-2026-12-05-t |
| laliga | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the match between Deportivo Alaves  | 1 | astatc-lal-ala-esp-2026-12-04-btts @0.49; astatc-lal-ala-esp-2026-12-04-btts @0.50 |
| laliga | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 80 | Will ALA vs ESP finish ESP wins 1-0? |  | atc-lal-ala-esp-2026-12-04-exact-score-0-1 @0.07; atc-lal-ala-esp-2026-12-04-exact-score-0 |
| laliga | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the first half between Deportivo Al | 1 | astatc-lal-ala-esp-2026-12-04-fh-btts @0.17; astatc-lal-ala-esp-2026-12-04-fh-btts @0.18 |
| laliga | SOCCER_GAME_FIRST_HALF_EXACT_SCORE | OTHER/UNKNOWN | 45 | Will ALA vs ESP be ESP wins 1-0 at halftime? |  | atc-lal-ala-esp-2026-12-04-fh-exact-score-0-1 @0.11; atc-lal-ala-esp-2026-12-04-fh-exact-s |
| laliga | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 15 | Will Real Racing Club be the first to score a goal on 2026-1 |  | astatc-lal-rrc-dep-2026-12-05-ftts-rrc (team 13405) @0.48; astatc-lal-rrc-dep-2026-12-05-f |
| laliga | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the second half between Deportivo A | 1 | astatc-lal-ala-esp-2026-12-04-sh-btts @0.22; astatc-lal-ala-esp-2026-12-04-sh-btts @0.25 |
| laliga | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 35 | Will VIL vs RSO's corners be above 10.5 on Dec 5, 2026? | 10.5 | astatc-lal-vil-rso-2026-12-05-cor-all-gt10pt5 @0.49; astatc-lal-vil-rso-2026-12-05-cor-all |
| laliga | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 60 | Will Lucas Boye record at least 2 goals in ALA vs ESP? | 2 | astatc-lal-ala-esp-2026-12-04-g-lallucboy-gte2 (team 3455) @0.11; astatc-lal-ala-esp-2026- |
| laliga | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 20 | Will the Deportivo Alaves cover -1.5 vs the RCD Espanyol de  | -1.5 | asc-lal-ala-esp-2026-12-04-fh-neg-1pt5 (team 3455) @0.09; asc-lal-ala-esp-2026-12-04-fh-ne |
| laliga | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 25 | Will the total in ALA vs ESP be more than 0.5? | 0.5 | tsc-lal-ala-esp-2026-12-04-fh-0pt5 @0.65; tsc-lal-ala-esp-2026-12-04-fh-0pt5 @0.66 |
| laliga | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 15 | Will ALA vs ESP be tied at halftime? |  | atc-lal-ala-esp-2026-12-04-fh-draw @0.44; atc-lal-ala-esp-2026-12-04-fh-draw @0.45 |
| laliga | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 22 | Will the Deportivo Alaves cover -1.5 vs the RCD Espanyol de  | -1.5 | asc-lal-ala-esp-2026-12-04-neg-1pt5 (team 3455) @0.23; asc-lal-ala-esp-2026-12-04-neg-1pt5 |
| laliga | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 30 | Will the total in ALA vs ESP be more than 2.5? | 2.5 | tsc-lal-ala-esp-2026-12-04-2pt5 @0.43; tsc-lal-ala-esp-2026-12-04-2pt5 @0.44 |
| laliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 42 | Will Deportivo Alaves win against RCD Espanyol de Barcelona  |  | atc-lal-ala-esp-2026-12-04-ala (team 3455) @0.50; atc-lal-ala-esp-2026-12-04-ala (team 345 |
| laliga | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 20 | Will the Deportivo Alaves cover -1.5 vs the RCD Espanyol de  | -1.5 | asc-lal-ala-esp-2026-12-04-sh-neg-1pt5 (team 3455) @0.10; asc-lal-ala-esp-2026-12-04-sh-ne |
| laliga | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 25 | Will the total in ALA vs ESP be more than 1.5? | 1.5 | tsc-lal-ala-esp-2026-12-04-sh-1pt5 @0.37; tsc-lal-ala-esp-2026-12-04-sh-1pt5 @0.38 |
| laliga | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 15 | Will RCD Espanyol de Barcelona win the second half against D |  | atc-lal-ala-esp-2026-12-04-sh-esp (team 3450) @0.21; atc-lal-ala-esp-2026-12-04-sh-esp (te |
| laliga | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 30 | Will Rayo Vallecano de Madrid score more than 1.5 goals in 9 | 1.5 | tsc-lal-ray-lev-2026-12-05-ttg-ray-1pt5 (team 3448) @0.52; tsc-lal-ray-lev-2026-12-05-ttg- |
| laliga | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 20 | Will RCD Espanyol de Barcelona score more than 0.5 goals in  | 0.5 | tsc-lal-ala-esp-2026-12-04-ttg-fh-esp-0pt5 (team 3450) @0.35; tsc-lal-ala-esp-2026-12-04-t |
| bundesliga | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 7 | Will both teams score in the match between FC Bayern Munchen | 1 | astatc-bun-fcb-scp-2026-12-04-btts @0.60; astatc-bun-fcb-scp-2026-12-04-btts @0.62 |
| bundesliga | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 112 | Will FCB vs SCP finish Other? |  | atc-bun-fcb-scp-2026-12-04-exact-score-other @0.68; atc-bun-fcb-scp-2026-12-04-exact-score |
| bundesliga | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 7 | Will both teams score in the first half between FC Bayern Mu | 1 | astatc-bun-fcb-scp-2026-12-04-fh-btts @0.26; astatc-bun-fcb-scp-2026-12-04-fh-btts @0.27 |
| bundesliga | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 21 | Will Eintracht Frankfurt be the first to score a goal on 202 |  | astatc-bun-fra-bre-2026-12-05-ftts-fra (team 3407) @0.53; astatc-bun-fra-bre-2026-12-05-ft |
| bundesliga | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 7 | Will both teams score in the second half between FC Bayern M | 1 | astatc-bun-fcb-scp-2026-12-04-sh-btts @0.34; astatc-bun-fcb-scp-2026-12-04-sh-btts @0.37 |
| bundesliga | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 49 | Will LEV vs BMG's corners be above 10.5 on Dec 5, 2026? | 10.5 | astatc-bun-lev-bmg-2026-12-05-cor-all-gt10pt5 @0.44; astatc-bun-lev-bmg-2026-12-05-cor-all |
| bundesliga | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 63 | Will Stefano Marino record at least 3 goals in FCB vs SCP? | 3 | astatc-bun-fcb-scp-2026-12-04-g-bunstemar-gte3 (team 5707) @0.04; astatc-bun-fcb-scp-2026- |
| bundesliga | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 28 | Will the FC Bayern Munchen cover -1.5 vs the SC Paderborn 07 | -1.5 | asc-bun-fcb-scp-2026-12-04-fh-neg-1pt5 (team 3409) @0.37; asc-bun-fcb-scp-2026-12-04-fh-ne |
| bundesliga | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 35 | Will the total in FCB vs SCP be more than 1.5? | 1.5 | tsc-bun-fcb-scp-2026-12-04-fh-1pt5 @0.59; tsc-bun-fcb-scp-2026-12-04-fh-1pt5 @0.60 |
| bundesliga | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 21 | Will FCB vs SCP be tied at halftime? |  | atc-bun-fcb-scp-2026-12-04-fh-draw @0.23; atc-bun-fcb-scp-2026-12-04-fh-draw @0.25 |
| bundesliga | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 28 | Will the FC Bayern Munchen cover -2.5 vs the SC Paderborn 07 | -2.5 | asc-bun-fcb-scp-2026-12-04-neg-2pt5 (team 3409) @0.46; asc-bun-fcb-scp-2026-12-04-neg-2pt5 |
| bundesliga | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 42 | Will the total in FCB vs SCP be more than 4.5? | 4.5 | tsc-bun-fcb-scp-2026-12-04-4pt5 @0.45; tsc-bun-fcb-scp-2026-12-04-4pt5 @0.46 |
| bundesliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 42 | Will FC Bayern Munchen win against SC Paderborn 07 in the Bu |  | atc-bun-fcb-scp-2026-12-04-fcb (team 3409) @0.84; atc-bun-fcb-scp-2026-12-04-fcb (team 340 |
| bundesliga | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 28 | Will the FC Bayern Munchen cover -1.5 vs the SC Paderborn 07 | -1.5 | asc-bun-fcb-scp-2026-12-04-sh-neg-1pt5 (team 3409) @0.45; asc-bun-fcb-scp-2026-12-04-sh-ne |
| bundesliga | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 35 | Will the total in FCB vs SCP be more than 2.5? | 2.5 | tsc-bun-fcb-scp-2026-12-04-sh-2pt5 @0.45; tsc-bun-fcb-scp-2026-12-04-sh-2pt5 @0.46 |
| bundesliga | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 21 | Will the second half of FCB vs SCP be a draw? |  | atc-bun-fcb-scp-2026-12-04-sh-draw @0.18; atc-bun-fcb-scp-2026-12-04-sh-draw @0.21 |
| bundesliga | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 42 | Will RB Leipzig score more than 2.5 goals in 90 minutes plus | 2.5 | tsc-bun-rbl-mai-2026-12-05-ttg-rbl-2pt5 (team 3415) @0.44; tsc-bun-rbl-mai-2026-12-05-ttg- |
| bundesliga | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 28 | Will FC Bayern Munchen score more than 1.5 goals in the firs | 1.5 | tsc-bun-fcb-scp-2026-12-04-ttg-fh-fcb-1pt5 (team 3409) @0.47; tsc-bun-fcb-scp-2026-12-04-t |
| seriea | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 4 | Will both teams score in the match between SSC Napoli and US | 1 | astatc-sea-nap-lec-2026-12-05-btts @0.49; astatc-sea-nap-lec-2026-12-05-btts @0.50 |
| seriea | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 64 | Will BOL vs ROM finish Draw 2-2? |  | atc-sea-bol-rom-2026-12-04-exact-score-2-2 @0.05; atc-sea-bol-rom-2026-12-04-exact-score-2 |
| seriea | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 4 | Will both teams score in the first half between Bologna FC 1 | 1 | astatc-sea-bol-rom-2026-12-04-fh-btts @0.19; astatc-sea-bol-rom-2026-12-04-fh-btts @0.20 |
| seriea | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 12 | Will Bologna FC 1909 be the first to score a goal on 2026-12 |  | astatc-sea-bol-rom-2026-12-04-ftts-bol (team 3426) @0.31; astatc-sea-bol-rom-2026-12-04-ft |
| seriea | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 4 | Will both teams score in the second half between Bologna FC  | 1 | astatc-sea-bol-rom-2026-12-04-sh-btts @0.26; astatc-sea-bol-rom-2026-12-04-sh-btts @0.29 |
| seriea | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 28 | Will MON vs COM's corners be above 9.5 on Dec 5, 2026? | 9.5 | astatc-sea-mon-com-2026-12-05-cor-all-gt9pt5 @0.43; astatc-sea-mon-com-2026-12-05-cor-all- |
| seriea | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 15 | Will Donyell Malen record at least 1 goals in BOL vs ROM? | 1 | astatc-sea-bol-rom-2026-12-04-g-seadonmal-gte1 (team 3420) @0.48; astatc-sea-bol-rom-2026- |
| seriea | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 16 | Will the Bologna FC 1909 cover 1.5 vs the AS Roma in BOL vs  | 1.5 | asc-sea-bol-rom-2026-12-04-fh-pos-1pt5 (team 3426) @0.87; asc-sea-bol-rom-2026-12-04-fh-po |
| seriea | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 20 | Will the total in BOL vs ROM be more than 1.5? | 1.5 | tsc-sea-bol-rom-2026-12-04-fh-1pt5 @0.34; tsc-sea-bol-rom-2026-12-04-fh-1pt5 @0.35 |
| seriea | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 12 | Will Bologna FC 1909 lead AS Roma at halftime? |  | atc-sea-bol-rom-2026-12-04-fh-bol (team 3426) @0.18; atc-sea-bol-rom-2026-12-04-fh-bol (te |
| seriea | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 16 | Will the Bologna FC 1909 cover 1.5 vs the AS Roma in BOL vs  | 1.5 | asc-sea-bol-rom-2026-12-04-pos-1pt5 (team 3426) @0.69; asc-sea-bol-rom-2026-12-04-pos-1pt5 |
| seriea | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 24 | Will the total in BOL vs ROM be more than 2.5? | 2.5 | tsc-sea-bol-rom-2026-12-04-2pt5 @0.52; tsc-sea-bol-rom-2026-12-04-2pt5 @0.53 |
| seriea | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 36 | Will Bologna FC 1909 win against AS Roma in the Serie A matc |  | atc-sea-bol-rom-2026-12-04-bol (team 3426) @0.19; atc-sea-bol-rom-2026-12-04-bol (team 342 |
| seriea | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 16 | Will the Bologna FC 1909 cover 1.5 vs the AS Roma in BOL vs  | 1.5 | asc-sea-bol-rom-2026-12-04-sh-pos-1pt5 (team 3426) @0.83; asc-sea-bol-rom-2026-12-04-sh-po |
| seriea | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 20 | Will the total in BOL vs ROM be more than 1.5? | 1.5 | tsc-sea-bol-rom-2026-12-04-sh-1pt5 @0.44; tsc-sea-bol-rom-2026-12-04-sh-1pt5 @0.45 |
| seriea | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 12 | Will Bologna FC 1909 win the second half against AS Roma? |  | atc-sea-bol-rom-2026-12-04-sh-bol (team 3426) @0.19; atc-sea-bol-rom-2026-12-04-sh-bol (te |
| seriea | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 24 | Will FC Internazionale Milano score more than 2.5 goals in 9 | 2.5 | tsc-sea-fro-int-2026-12-05-ttg-int-2pt5 (team 3427) @0.48; tsc-sea-fro-int-2026-12-05-ttg- |
| seriea | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 16 | Will AS Roma score more than 1.5 goals in the first half of  | 1.5 | tsc-sea-bol-rom-2026-12-04-ttg-fh-rom-1pt5 (team 3420) @0.18; tsc-sea-bol-rom-2026-12-04-t |
| ligue1 | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 6 | Will both teams score in the match between Paris FC and Le M | 1 | astatc-lg1-pfc-lmf-2026-12-05-btts @0.53; astatc-lg1-pfc-lmf-2026-12-05-btts @0.54 |
| ligue1 | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 96 | Will TOU vs PSG finish Draw 1-1? |  | atc-lg1-tou-psg-2026-12-04-exact-score-1-1 @0.07; atc-lg1-tou-psg-2026-12-04-exact-score-1 |
| ligue1 | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 6 | Will both teams score in the first half between Toulouse FC  | 1 | astatc-lg1-tou-psg-2026-12-04-fh-btts @0.25; astatc-lg1-tou-psg-2026-12-04-fh-btts @0.26 |
| ligue1 | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 18 | Will Paris Saint-Germain FC be the first to score a goal on  |  | astatc-lg1-tou-psg-2026-12-04-ftts-psg (team 25622) @0.69; astatc-lg1-tou-psg-2026-12-04-f |
| ligue1 | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 6 | Will both teams score in the second half between Toulouse FC | 1 | astatc-lg1-tou-psg-2026-12-04-sh-btts @0.32; astatc-lg1-tou-psg-2026-12-04-sh-btts @0.35 |
| ligue1 | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 42 | Will TOU vs PSG's corners be above 8.5 on Dec 4, 2026? | 8.5 | astatc-lg1-tou-psg-2026-12-04-cor-all-gt8pt5 @0.49; astatc-lg1-tou-psg-2026-12-04-cor-all- |
| ligue1 | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 21 | Will Casper Tengstedt record at least 1 goals in TOU vs PSG? | 1 | astatc-lg1-tou-psg-2026-12-04-g-casten-gte1 (team 25611) @0.25; astatc-lg1-tou-psg-2026-12 |
| ligue1 | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 24 | Will the Toulouse FC cover 1.5 vs the Paris Saint-Germain FC | 1.5 | asc-lg1-tou-psg-2026-12-04-fh-pos-1pt5 (team 25611) @0.76; asc-lg1-tou-psg-2026-12-04-fh-p |
| ligue1 | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 30 | Will the total in TOU vs PSG be more than 1.5? | 1.5 | tsc-lg1-tou-psg-2026-12-04-fh-1pt5 @0.46; tsc-lg1-tou-psg-2026-12-04-fh-1pt5 @0.47 |
| ligue1 | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 18 | Will TOU vs PSG be tied at halftime? |  | atc-lg1-tou-psg-2026-12-04-fh-draw @0.31; atc-lg1-tou-psg-2026-12-04-fh-draw @0.33 |
| ligue1 | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 24 | Will the Toulouse FC cover 1.5 vs the Paris Saint-Germain FC | 1.5 | asc-lg1-tou-psg-2026-12-04-pos-1pt5 (team 25611) @0.54; asc-lg1-tou-psg-2026-12-04-pos-1pt |
| ligue1 | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 36 | Will the total in TOU vs PSG be more than 3.5? | 3.5 | tsc-lg1-tou-psg-2026-12-04-3pt5 @0.48; tsc-lg1-tou-psg-2026-12-04-3pt5 @0.49 |
| ligue1 | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 30 | Will Toulouse FC win against Paris Saint-Germain FC in the L |  | atc-lg1-tou-psg-2026-12-04-tou (team 25611) @0.12; atc-lg1-tou-psg-2026-12-04-tou (team 25 |
| ligue1 | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 24 | Will the Toulouse FC cover 1.5 vs the Paris Saint-Germain FC | 1.5 | asc-lg1-tou-psg-2026-12-04-sh-pos-1pt5 (team 25611) @0.72; asc-lg1-tou-psg-2026-12-04-sh-p |
| ligue1 | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 30 | Will the total in TOU vs PSG be more than 1.5? | 1.5 | tsc-lg1-tou-psg-2026-12-04-sh-1pt5 @0.58; tsc-lg1-tou-psg-2026-12-04-sh-1pt5 @0.59 |
| ligue1 | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 18 | Will the second half of TOU vs PSG be a draw? |  | atc-lg1-tou-psg-2026-12-04-sh-draw @0.24; atc-lg1-tou-psg-2026-12-04-sh-draw @0.28 |
| ligue1 | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 36 | Will Racing Club de Lens score more than 2.5 goals in 90 min | 2.5 | tsc-lg1-rcl-hac-2026-12-05-ttg-rcl-2pt5 (team 25625) @0.47; tsc-lg1-rcl-hac-2026-12-05-ttg |
| ligue1 | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 24 | Will Paris Saint-Germain FC score more than 0.5 goals in the | 0.5 | tsc-lg1-tou-psg-2026-12-04-ttg-fh-psg-0pt5 (team 25622) @0.68; tsc-lg1-tou-psg-2026-12-04- |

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
| masttour | Masters Tournament | True |
| maur | Mauritius Open | True |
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
