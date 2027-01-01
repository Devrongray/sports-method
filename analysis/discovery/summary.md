# Polymarket US discovery 2027-01-01T16:35:25+00:00

474 leagues listed.

| Sport | Slug | Listed | Events | Next 36h | Main lines to record (next 36h) | Unclassified types | Note |
|---|---|---|---|---|---|---|---|
| mlb | mlb | yes | 0 | 0 | 0 | - | candidates: mlb |
| nba | nba | yes | 44 | 16 | 388 | BASKETBALL_PLAYER_ASSISTS, BASKETBALL_PLAYER_POINTS, BASKETBALL_PLAYER_REBOUNDS, BASKETBALL_TEAM_TOTAL_POINTS, BASKETBALL_TEAM_TOTAL_POINTS_FIRST_HALF, BASKETBALL_PLAYER_THREES, BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS, BASKETBALL_PLAYER_BLOCKS, BASKETBALL_GAME_RACE_TO_POINTS, BASKETBALL_PLAYER_DOUBLE_DOUBLE, BASKETBALL_PLAYER_STEALS, BASKETBALL_TEAM_TOTAL_POINTS_SECOND_HALF, BASKETBALL_GAME_WINNING_MARGIN, BASKETBALL_PLAYER_TRIPLE_DOUBLE, BASKETBALL_GAME_OVERTIME |  |
| ncaab | cbb | yes | 692 | 149 | 219 | BASKETBALL_TEAM_TOTAL_POINTS, BASKETBALL_GAME_RACE_TO_POINTS |  |
| nhl | nhl | yes | 40 | 19 | 399 | HOCKEY_TEAM_TOTAL_GOALS, HOCKEY_TEAM_SAVES, HOCKEY_PLAYER_POINTS, HOCKEY_PLAYER_ASSISTS, HOCKEY_PLAYER_GOALS, HOCKEY_GAME_OVERTIME |  |
| nfl | nfl | yes | 15 | 2 | 14 | FOOTBALL_PLAYER_PASSING_YARDS, FOOTBALL_PLAYER_RECEIVING_YARDS, FOOTBALL_PLAYER_RUSHING_YARDS, FOOTBALL_PLAYER_RUSHING_ATTEMPTS, FOOTBALL_PLAYER_RECEPTIONS, FOOTBALL_TEAM_TOTAL_OFFENSIVE_YARDS, FOOTBALL_TEAM_TOTAL_FIELD_GOALS_MADE, FOOTBALL_PLAYER_PASSING_TOUCHDOWNS, FOOTBALL_GAME_RACE_TO_POINTS, FOOTBALL_PLAYER_MOST_PASSING_YARDS, FOOTBALL_PLAYER_PASSING_ATTEMPTS, FOOTBALL_PLAYER_LONGEST_RECEPTION, FOOTBALL_GAME_FIRST_SCORE, FOOTBALL_TEAM_TOTAL_TOUCHDOWNS, FOOTBALL_GAME_FIRST_TOUCHDOWN, FOOTBALL_PLAYER_PASSING_COMPLETIONS, FOOTBALL_PLAYER_FANTASY_POINTS_PPR, FOOTBALL_GAME_DOUBLE_RESULT, FOOTBALL_PLAYER_INTERCEPTIONS_THROWN, FOOTBALL_PLAYER_TOUCHDOWNS, FOOTBALL_GAME_TOTAL_TWO_POINT_CONVERSIONS, FOOTBALL_GAME_EXACT_MARGIN, FOOTBALL_PLAYER_TEAM_FIRST_TOUCHDOWN, FOOTBALL_GAME_TOTAL_DEFENSIVE_SPECIAL_TEAMS_TOUCHDOWNS, FOOTBALL_PLAYER_FIRST_TOUCHDOWN, FOOTBALL_GAME_SAFETY, FOOTBALL_GAME_OVERTIME, FOOTBALL_PLAYER_SCRIMMAGE_YARDS |  |
| cs2 | cs2 | yes | 17 | 11 | 39 | - |  |
| lol | lol | yes | 0 | 0 | 0 | - | candidates: etpl, nbasl, lol, blw, mlc, mlp, cpl, spl, egpl, sclc, kl1, cpbl, swsl, swcl, t20gsl |
| epl | epl | yes | 20 | 8 | 96 | SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_FIRST_HALF_EXACT_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_GAME_SECOND_HALF_FIRST_TEAM_TO_SCORE, SOCCER_TEAM_TOTAL_GOALS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_FIRST_HALF_FIRST_TEAM_TO_SCORE, SOCCER_GAME_BTTS, SOCCER_PLAYER_GOALS, SOCCER_GAME_FIRST_HALF_BTTS |  |
| laliga | lal | yes | 13 | 4 | 48 | SOCCER_PLAYER_GOALS, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_BTTS, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_FIRST_HALF_EXACT_SCORE, SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_SECOND_HALF_BTTS |  |
| bundesliga | bun | yes | 6 | 0 | 0 | - |  |
| seriea | sea | yes | 21 | 5 | 60 | SOCCER_PLAYER_GOALS, SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_GAME_BTTS, SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF |  |
| ligue1 | lg1 | yes | 9 | 5 | 60 | SOCCER_GAME_TOTAL_CORNERS, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_BTTS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_PLAYER_GOALS |  |

## Market types seen, with one example each

| Sport | Raw type | Class/segment | Count | Example question | Line | Sides |
|---|---|---|---|---|---|---|
| nba | BASKETBALL_GAME_OVERTIME | OTHER/UNKNOWN | 16 | Will CLE Cavaliers vs. CHA Hornets go to overtime? | 0.5 | astatc-nba-cle-cha-2027-01-02-ot @0.01; astatc-nba-cle-cha-2027-01-02-ot @0.10 |
| nba | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 464 | Will the DEN Nuggets reach 10 points before the NY Knicks? | 10 | astatc-nba-ny-den-2027-01-02-race10-den (team 40) @0.49; astatc-nba-ny-den-2027-01-02-race |
| nba | BASKETBALL_GAME_WINNING_MARGIN | OTHER/UNKNOWN | 160 | Will the SA Spurs beat the WAS Wizards by 21+ points? |  | astatc-nba-sa-was-2027-01-01-wm-sa-21p @0.24; astatc-nba-sa-was-2027-01-01-wm-sa-21p @0.25 |
| nba | BASKETBALL_PLAYER_ASSISTS | OTHER/UNKNOWN | 242 | Will Jalen Duren record at least 2 assists in ORL Magic vs.  | 2 | astatc-nba-orl-det-2027-01-01-ast-jaldur-gte2 (team 23) @0.49; astatc-nba-orl-det-2027-01- |
| nba | BASKETBALL_PLAYER_BLOCKS | OTHER/UNKNOWN | 98 | Will Victor Wembanyama record at least 2 blocks in SA Spurs  | 2 | astatc-nba-sa-was-2027-01-01-blk-vicwem-gte2 (team 33) @0.78; astatc-nba-sa-was-2027-01-01 |
| nba | BASKETBALL_PLAYER_DOUBLE_DOUBLE | OTHER/UNKNOWN | 42 | Will Kel'el Ware record a double-double in PHI 76ers vs. MIL |  | astatc-nba-phi-mil-2027-01-01-dd-kelwar (team 41) @0.49; astatc-nba-phi-mil-2027-01-01-dd- |
| nba | BASKETBALL_PLAYER_POINTS | OTHER/UNKNOWN | 305 | Will Lauri Markkanen record at least 20 points in BOS Celtic | 20 | astatc-nba-bos-uta-2027-01-01-pts-laumar-gte20 (team 35) @0.49; astatc-nba-bos-uta-2027-01 |
| nba | BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS | OTHER/UNKNOWN | 303 | Will Stephon Castle record at least 20 combined points, rebo | 20 | astatc-nba-sa-was-2027-01-01-pra-stecas-gte20 (team 33) @0.86; astatc-nba-sa-was-2027-01-0 |
| nba | BASKETBALL_PLAYER_REBOUNDS | OTHER/UNKNOWN | 310 | Will Victor Wembanyama record at least 4 total rebounds in S | 4 | astatc-nba-sa-was-2027-01-01-reb-vicwem-gte4 (team 33) @0.98; astatc-nba-sa-was-2027-01-01 |
| nba | BASKETBALL_PLAYER_STEALS | OTHER/UNKNOWN | 154 | Will Devin Vassell record at least 1 steals in SA Spurs vs.  | 1 | astatc-nba-sa-was-2027-01-01-stl-devvas-gte1 (team 33) @0.74; astatc-nba-sa-was-2027-01-01 |
| nba | BASKETBALL_PLAYER_THREES | OTHER/UNKNOWN | 305 | Will Alperen Sengun record at least 1 three-point field goal | 1 | astatc-nba-dal-hou-2027-01-01-3pm-alpsen-gte1 (team 18) @0.49; astatc-nba-dal-hou-2027-01- |
| nba | BASKETBALL_PLAYER_TRIPLE_DOUBLE | OTHER/UNKNOWN | 6 | Will Stephon Castle record a triple-double in SA Spurs vs. W |  | astatc-nba-sa-was-2027-01-01-td-stecas (team 33) @0.02; astatc-nba-sa-was-2027-01-01-td-st |
| nba | BASKETBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 114 | Will the SA Spurs cover -7.5 vs the WAS Wizards in the first | -7.5 | asc-nba-sa-was-2027-01-01-fh-neg-7pt5 (team 33) @0.50; asc-nba-sa-was-2027-01-01-fh-neg-7p |
| nba | BASKETBALL_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 102 | Will the first half total in SA Spurs vs. WAS Wizards be mor | 112.5 | tsc-nba-sa-was-2027-01-01-fh-112pt5 @0.47; tsc-nba-sa-was-2027-01-01-fh-112pt5 @0.48 |
| nba | BASKETBALL_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 48 | Will the SA Spurs win the first half vs the WAS Wizards? |  | atc-nba-sa-was-2027-01-01-fh-sa (team 33) @0.74; atc-nba-sa-was-2027-01-01-fh-sa (team 33) |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_SPREAD | SPREAD/FIRST_QUARTER | 60 | Will the SA Spurs cover -4.5 vs the WAS Wizards in the first | -4.5 | asc-nba-sa-was-2027-01-01-q1-neg-4pt5 (team 33) @0.49; asc-nba-sa-was-2027-01-01-q1-neg-4p |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_TOTAL | TOTAL/FIRST_QUARTER | 78 | Will the first quarter total in SA Spurs vs. WAS Wizards be  | 56.5 | tsc-nba-sa-was-2027-01-01-q1-56pt5 @0.48; tsc-nba-sa-was-2027-01-01-q1-56pt5 @0.49 |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_WINNER | WINNER/FIRST_QUARTER | 48 | Will the SA Spurs win the first quarter vs the WAS Wizards? |  | atc-nba-sa-was-2027-01-01-q1-sa (team 33) @0.67; atc-nba-sa-was-2027-01-01-q1-sa (team 33) |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_SPREAD | SPREAD/FOURTH_QUARTER | 72 | Will the SA Spurs cover -2.5 vs the WAS Wizards in the fourt | -2.5 | asc-nba-sa-was-2027-01-01-q4-neg-2pt5 (team 33) @0.44; asc-nba-sa-was-2027-01-01-q4-neg-2p |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_TOTAL | TOTAL/FOURTH_QUARTER | 78 | Will the fourth quarter total in SA Spurs vs. WAS Wizards be | 51.5 | tsc-nba-sa-was-2027-01-01-q4-51pt5 @0.51; tsc-nba-sa-was-2027-01-01-q4-51pt5 @0.52 |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_WINNER | WINNER/FOURTH_QUARTER | 48 | Will the SA Spurs win the fourth quarter vs the WAS Wizards? |  | atc-nba-sa-was-2027-01-01-q4-sa (team 33) @0.58; atc-nba-sa-was-2027-01-01-q4-sa (team 33) |
| nba | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 203 | Will the SA Spurs cover -12.5 vs the WAS Wizards in SA Spurs | -12.5 | asc-nba-sa-was-2027-01-01-neg-12pt5 (team 33) @0.50; asc-nba-sa-was-2027-01-01-neg-12pt5 ( |
| nba | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 184 | Will the total in SA Spurs vs. WAS Wizards be more than 215. | 215.5 | tsc-nba-sa-was-2027-01-01-215pt5 @0.52; tsc-nba-sa-was-2027-01-01-215pt5 @0.53 |
| nba | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 44 | Who will win in the upcoming basketball event SA Spurs vs WA |  | aec-nba-sa-was-2027-01-01-v2 (team 33) @0.85; aec-nba-sa-was-2027-01-01-v2 (team 36) @0.85 |
| nba | BASKETBALL_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 114 | Will the SA Spurs cover -4.5 vs the WAS Wizards in the secon | -4.5 | asc-nba-sa-was-2027-01-01-sh-neg-4pt5 (team 33) @0.48; asc-nba-sa-was-2027-01-01-sh-neg-4p |
| nba | BASKETBALL_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 114 | Will the second half total in SA Spurs vs. WAS Wizards be mo | 106.5 | tsc-nba-sa-was-2027-01-01-sh-106pt5 @0.47; tsc-nba-sa-was-2027-01-01-sh-106pt5 @0.48 |
| nba | BASKETBALL_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 48 | Will the SA Spurs win the second half vs the WAS Wizards? |  | atc-nba-sa-was-2027-01-01-sh-sa (team 33) @0.65; atc-nba-sa-was-2027-01-01-sh-sa (team 33) |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_SPREAD | SPREAD/SECOND_QUARTER | 72 | Will the SA Spurs cover -3.5 vs the WAS Wizards in the secon | -3.5 | asc-nba-sa-was-2027-01-01-q2-neg-3pt5 (team 33) @0.47; asc-nba-sa-was-2027-01-01-q2-neg-3p |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_TOTAL | TOTAL/SECOND_QUARTER | 78 | Will the second quarter total in SA Spurs vs. WAS Wizards be | 55.5 | tsc-nba-sa-was-2027-01-01-q2-55pt5 @0.49; tsc-nba-sa-was-2027-01-01-q2-55pt5 @0.50 |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_WINNER | WINNER/SECOND_QUARTER | 48 | Will the SA Spurs win the second quarter vs the WAS Wizards? |  | atc-nba-sa-was-2027-01-01-q2-sa (team 33) @0.61; atc-nba-sa-was-2027-01-01-q2-sa (team 33) |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_SPREAD | SPREAD/THIRD_QUARTER | 72 | Will the SA Spurs cover -3.5 vs the WAS Wizards in the third | -3.5 | asc-nba-sa-was-2027-01-01-q3-neg-3pt5 (team 33) @0.51; asc-nba-sa-was-2027-01-01-q3-neg-3p |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_TOTAL | TOTAL/THIRD_QUARTER | 78 | Will the third quarter total in SA Spurs vs. WAS Wizards be  | 53.5 | tsc-nba-sa-was-2027-01-01-q3-53pt5 @0.51; tsc-nba-sa-was-2027-01-01-q3-53pt5 @0.52 |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_WINNER | WINNER/THIRD_QUARTER | 48 | Will the SA Spurs win the third quarter vs the WAS Wizards? |  | atc-nba-sa-was-2027-01-01-q3-sa (team 33) @0.60; atc-nba-sa-was-2027-01-01-q3-sa (team 33) |
| nba | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 228 | Will SA Spurs score more than 115.5 points in SA Spurs vs. W | 115.5 | tsc-nba-sa-was-2027-01-01-tt-sa-fg-115pt5 (team 33) @0.49; tsc-nba-sa-was-2027-01-01-tt-sa |
| nba | BASKETBALL_TEAM_TOTAL_POINTS_FIRST_HALF | OTHER/UNKNOWN | 132 | Will WAS Wizards score more than 41.5 points in the first ha | 41.5 | tsc-nba-sa-was-2027-01-01-tt-was-fh-41pt5 (team 36) @0.88; tsc-nba-sa-was-2027-01-01-tt-wa |
| nba | BASKETBALL_TEAM_TOTAL_POINTS_SECOND_HALF | OTHER/UNKNOWN | 60 | Will WAS Wizards score more than 47.5 points in the second h | 47.5 | tsc-nba-sa-was-2027-01-01-tt-was-sh-47pt5 (team 36) @0.64; tsc-nba-sa-was-2027-01-01-tt-wa |
| ncaab | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 20 | Will UIC reach 50 points before Belmont? | 50 | astatc-cbb-illchi-belm-2027-01-01-race50-illchi (team 1816) @0.46; astatc-cbb-illchi-belm- |
| ncaab | BASKETBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 60 | Will UNC Asheville cover +0.5 vs USC Upstate in the first ha | 0.5 | asc-cbb-ncashe-scup-2027-01-01-fh-pos-0pt5 (team 1739) @0.51; asc-cbb-ncashe-scup-2027-01- |
| ncaab | BASKETBALL_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 60 | Will the first half total in UNC Asheville vs. USC Upstate b | 68.5 | tsc-cbb-ncashe-scup-2027-01-01-fh-68pt5 @0.43; tsc-cbb-ncashe-scup-2027-01-01-fh-68pt5 @0. |
| ncaab | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 560 | Will UNC Asheville cover -1.5 vs USC Upstate in UNC Ashevill | -1.5 | asc-cbb-ncashe-scup-2027-01-01-neg-1pt5 (team 1739) @0.47; asc-cbb-ncashe-scup-2027-01-01- |
| ncaab | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 589 | Will the total in UNC Asheville vs. USC Upstate be more than | 143.5 | tsc-cbb-ncashe-scup-2027-01-01-143pt5 @0.50; tsc-cbb-ncashe-scup-2027-01-01-143pt5 @0.52 |
| ncaab | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 692 | Who will win in the upcoming basketball event UNC Asheville  |  | aec-cbb-ncashe-scup-2027-01-01 (team 1739) @0.50; aec-cbb-ncashe-scup-2027-01-01 (team 170 |
| ncaab | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 72 | Will UNC Asheville score more than 72.5 points in UNC Ashevi | 72.5 | tsc-cbb-ncashe-scup-2027-01-01-tt-ncashe-fg-72pt5 (team 1739) @0.46; tsc-cbb-ncashe-scup-2 |
| nhl | HOCKEY_GAME_OVERTIME | OTHER/UNKNOWN | 19 | Will the NHL hockey game between Panthers and Predators on 2 | 0.5 | astatc-nhl-fla-nas-2027-01-01-ot (team 1504) @0.23; astatc-nhl-fla-nas-2027-01-01-ot (team |
| nhl | HOCKEY_PLAYER_ASSISTS | OTHER/UNKNOWN | 160 | Will Matthew Tkachuk record at least 1 assists in FLA vs NSH | 1 | astatc-nhl-fla-nas-2027-01-01-ast-mattka-gte1 (team 1491) @0.49; astatc-nhl-fla-nas-2027-0 |
| nhl | HOCKEY_PLAYER_GOALS | OTHER/UNKNOWN | 192 | Will Filip Forsberg record at least 1 goals in FLA vs NSH? | 1 | astatc-nhl-fla-nas-2027-01-01-goals-filfor-gte1 (team 1504) @0.38; astatc-nhl-fla-nas-2027 |
| nhl | HOCKEY_PLAYER_POINTS | OTHER/UNKNOWN | 207 | Will Frank Nazar record at least 1 points in BOS vs CHI? | 1 | astatc-nhl-bos-chi-2027-01-01-pts-franaz-gte1 (team 1500) @0.52; astatc-nhl-bos-chi-2027-0 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_SPREAD | SPREAD/FIRST_PERIOD | 38 | Will FLA Panthers cover -1.5 vs NSH Predators in the first p | -1.5 | asc-nhl-fla-nas-2027-01-01-p1-neg-1pt5 (team 1491) @0.11; asc-nhl-fla-nas-2027-01-01-p1-ne |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_TOTAL | TOTAL/FIRST_PERIOD | 76 | Will FLA vs NSH have more than 1.5 goals in the first period | 1.5 | tsc-nhl-fla-nas-2027-01-01-p1-1pt5 @0.53; tsc-nhl-fla-nas-2027-01-01-p1-1pt5 @0.54 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_WINNER | WINNER/FIRST_PERIOD | 57 | Will FLA Panthers win the first period of FLA vs NSH? |  | atc-nhl-fla-nas-2027-01-01-p1-fla (team 1491) @0.36; atc-nhl-fla-nas-2027-01-01-p1-fla (te |
| nhl | HOCKEY_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 114 | Will the FLA Panthers cover -1.5 vs the NSH Predators in FLA | -1.5 | asc-nhl-fla-nas-2027-01-01-neg-1pt5 (team 1491) @0.34; asc-nhl-fla-nas-2027-01-01-neg-1pt5 |
| nhl | HOCKEY_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 152 | Will the total in FLA vs NSH be more than 6.5? | 6.5 | tsc-nhl-fla-nas-2027-01-01-6pt5 @0.46; tsc-nhl-fla-nas-2027-01-01-6pt5 @0.47 |
| nhl | HOCKEY_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 40 | Who will win in the upcoming hockey event FLA Panthers vs NS |  | aec-nhl-fla-nas-2027-01-01 (team 1491) @0.57; aec-nhl-fla-nas-2027-01-01 (team 1504) @0.58 |
| nhl | HOCKEY_TEAM_REGULATION_WINNER | WINNER/REGULATION | 57 | Will FLA Panthers lead after regulation of FLA vs NSH? |  | atc-nhl-fla-nas-2027-01-01-reg-fla (team 1491) @0.43; atc-nhl-fla-nas-2027-01-01-reg-fla ( |
| nhl | HOCKEY_TEAM_SAVES | OTHER/UNKNOWN | 20 | Will NSH Predators record 22 or more saves in FLA vs NSH? | 22 | astatc-nhl-fla-nas-2027-01-01-saves-nas-gte22 (team 1504) @0.74; astatc-nhl-fla-nas-2027-0 |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_SPREAD | SPREAD/SECOND_PERIOD | 38 | Will FLA Panthers cover -1.5 vs NSH Predators in the second  | -1.5 | asc-nhl-fla-nas-2027-01-01-p2-neg-1pt5 (team 1491) @0.14; asc-nhl-fla-nas-2027-01-01-p2-ne |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_TOTAL | TOTAL/SECOND_PERIOD | 76 | Will FLA vs NSH have more than 1.5 goals in the second perio | 1.5 | tsc-nhl-fla-nas-2027-01-01-p2-1pt5 @0.62; tsc-nhl-fla-nas-2027-01-01-p2-1pt5 @0.63 |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_WINNER | WINNER/SECOND_PERIOD | 57 | Will FLA Panthers win the second period of FLA vs NSH? |  | atc-nhl-fla-nas-2027-01-01-p2-fla (team 1491) @0.38; atc-nhl-fla-nas-2027-01-01-p2-fla (te |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_SPREAD | SPREAD/THIRD_PERIOD | 38 | Will FLA Panthers cover -1.5 vs NSH Predators in the third p | -1.5 | asc-nhl-fla-nas-2027-01-01-p3-neg-1pt5 (team 1491) @0.16; asc-nhl-fla-nas-2027-01-01-p3-ne |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_TOTAL | TOTAL/THIRD_PERIOD | 76 | Will FLA vs NSH have more than 2.5 goals in the third period | 2.5 | tsc-nhl-fla-nas-2027-01-01-p3-2pt5 @0.40; tsc-nhl-fla-nas-2027-01-01-p3-2pt5 @0.41 |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_WINNER | WINNER/THIRD_PERIOD | 57 | Will FLA Panthers win the third period of FLA vs NSH? |  | atc-nhl-fla-nas-2027-01-01-p3-fla (team 1491) @0.40; atc-nhl-fla-nas-2027-01-01-p3-fla (te |
| nhl | HOCKEY_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 228 | Will PIT Penguins score more than 2.5 goals in MIN vs PIT? | 2.5 | tsc-nhl-min-pit-2027-01-01-tt-pit-2pt5 (team 1497) @0.50; tsc-nhl-min-pit-2027-01-01-tt-pi |
| nfl | FOOTBALL_GAME_DOUBLE_RESULT | OTHER/UNKNOWN | 18 | Halftime / Full Time: JAX 1H / JAX Game |  | astatc-nfl-was-jax-2027-01-02-htft-home-home @0.47; astatc-nfl-was-jax-2027-01-02-htft-hom |
| nfl | FOOTBALL_GAME_EXACT_MARGIN | OTHER/UNKNOWN | 14 | Exact Margin of Victory: JAC Jaguars by 15+ |  | astatc-nfl-was-jax-2027-01-02-margin-short-15-plus @0.24; astatc-nfl-was-jax-2027-01-02-ma |
| nfl | FOOTBALL_GAME_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 22 | Will the total in WAS Commanders vs. JAC Jaguars be more tha | 21.5 | tsc-nfl-was-jax-2027-01-02-1h-21pt5 @0.48; tsc-nfl-was-jax-2027-01-02-1h-21pt5 @0.50 |
| nfl | FOOTBALL_GAME_FIRST_QUARTER_TOTAL | TOTAL/FIRST_QUARTER | 24 | Will the total in WAS Commanders vs. JAC Jaguars be more tha | 7.5 | tsc-nfl-was-jax-2027-01-02-1q-7pt5 @0.46; tsc-nfl-was-jax-2027-01-02-1q-7pt5 @0.50 |
| nfl | FOOTBALL_GAME_FIRST_SCORE | OTHER/UNKNOWN | 6 | First Team to Score Points: Jacksonville Jaguars |  | astatc-nfl-was-jax-2027-01-02-fs-jax (team 62) @0.35; astatc-nfl-was-jax-2027-01-02-fs-jax |
| nfl | FOOTBALL_GAME_FIRST_TOUCHDOWN | OTHER/UNKNOWN | 6 | First Team to Score a Touchdown: Jacksonville Jaguars |  | astatc-nfl-was-jax-2027-01-02-ftd-jax (team 62) @0.57; astatc-nfl-was-jax-2027-01-02-ftd-j |
| nfl | FOOTBALL_GAME_FOURTH_QUARTER_TOTAL | TOTAL/FOURTH_QUARTER | 29 | Will the total in WAS Commanders vs. JAC Jaguars be more tha | 12.5 | tsc-nfl-was-jax-2027-01-02-4q-12pt5 @0.49; tsc-nfl-was-jax-2027-01-02-4q-12pt5 @0.53 |
| nfl | FOOTBALL_GAME_OVERTIME | OTHER/UNKNOWN | 2 | Overtime?: Over 0.5 | 0.5 | astatc-nfl-was-jax-2027-01-02-ot-0pt5 @0.04; astatc-nfl-was-jax-2027-01-02-ot-0pt5 @0.07 |
| nfl | FOOTBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 30 | Race to 35 Points: Neither Team | 35 | astatc-nfl-was-jax-2027-01-02-race35-none @0.77; astatc-nfl-was-jax-2027-01-02-race35-none |
| nfl | FOOTBALL_GAME_SAFETY | OTHER/UNKNOWN | 2 | Will there be a Safety?: Over 0.5 | 0.5 | astatc-nfl-was-jax-2027-01-02-safety-0pt5 @0.02; astatc-nfl-was-jax-2027-01-02-safety-0pt5 |
| nfl | FOOTBALL_GAME_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 22 | Will the total in WAS Commanders vs. JAC Jaguars be more tha | 21.5 | tsc-nfl-was-jax-2027-01-02-2h-21pt5 @0.47; tsc-nfl-was-jax-2027-01-02-2h-21pt5 @0.51 |
| nfl | FOOTBALL_GAME_SECOND_QUARTER_TOTAL | TOTAL/SECOND_QUARTER | 28 | Will the total in WAS Commanders vs. JAC Jaguars be more tha | 13.5 | tsc-nfl-was-jax-2027-01-02-2q-13pt5 @0.44; tsc-nfl-was-jax-2027-01-02-2q-13pt5 @0.47 |
| nfl | FOOTBALL_GAME_THIRD_QUARTER_TOTAL | TOTAL/THIRD_QUARTER | 28 | Will the total in WAS Commanders vs. JAC Jaguars be more tha | 8.5 | tsc-nfl-was-jax-2027-01-02-3q-8pt5 @0.49; tsc-nfl-was-jax-2027-01-02-3q-8pt5 @0.53 |
| nfl | FOOTBALL_GAME_TOTAL_DEFENSIVE_SPECIAL_TEAMS_TOUCHDOWNS | OTHER/UNKNOWN | 2 | Total Defensive/Special Teams Touchdowns: Over 0.5 | 0.5 | astatc-nfl-was-jax-2027-01-02-dstd-0pt5 @0.19; astatc-nfl-was-jax-2027-01-02-dstd-0pt5 @0. |
| nfl | FOOTBALL_GAME_TOTAL_TWO_POINT_CONVERSIONS | OTHER/UNKNOWN | 2 | Total Successful Two-Point Conversions: Over 0.5 | 0.5 | astatc-nfl-was-jax-2027-01-02-2pc-0pt5 @0.08; astatc-nfl-was-jax-2027-01-02-2pc-0pt5 @0.30 |
| nfl | FOOTBALL_PLAYER_FANTASY_POINTS_PPR | OTHER/UNKNOWN | 20 | Will Antonio Williams record 11+ fantasy points (PPR scoring | 11 | astatc-nfl-was-jax-2027-01-02-fpts-antwil-gte11 (team 79) @0.49; astatc-nfl-was-jax-2027-0 |
| nfl | FOOTBALL_PLAYER_FIRST_TOUCHDOWN | OTHER/UNKNOWN | 48 | Will Bhayshul Tuten score the first touchdown? |  | astatc-nfl-was-jax-2027-01-02-firsttd-bhatut (team 62) @0.14; astatc-nfl-was-jax-2027-01-0 |
| nfl | FOOTBALL_PLAYER_INTERCEPTIONS_THROWN | OTHER/UNKNOWN | 8 | Will Trevor Lawrence throw 1+ interceptions? | 1 | astatc-nfl-was-jax-2027-01-02-int-trelaw-gte1 (team 62) @0.52; astatc-nfl-was-jax-2027-01- |
| nfl | FOOTBALL_PLAYER_LONGEST_RECEPTION | OTHER/UNKNOWN | 8 | Will Parker Washington record 25+ longest reception? | 25 | astatc-nfl-was-jax-2027-01-02-lrec-parwas-gte25 (team 62) @0.41; astatc-nfl-was-jax-2027-0 |
| nfl | FOOTBALL_PLAYER_MOST_PASSING_YARDS | OTHER/UNKNOWN | 4 | Will Trevor Lawrence record the most passing yards? |  | astatc-nfl-was-jax-2027-01-02-mpyd-trelaw (team 62) @0.37; astatc-nfl-was-jax-2027-01-02-m |
| nfl | FOOTBALL_PLAYER_PASSING_ATTEMPTS | OTHER/UNKNOWN | 12 | Will Trevor Lawrence record 24+ passing attempts? | 24 | astatc-nfl-was-jax-2027-01-02-patt-trelaw-gte24 (team 62) @0.71; astatc-nfl-was-jax-2027-0 |
| nfl | FOOTBALL_PLAYER_PASSING_COMPLETIONS | OTHER/UNKNOWN | 12 | Will Jayden Daniels record 18+ passing completions? | 18 | astatc-nfl-was-jax-2027-01-02-pcmp-jaydan-gte18 (team 79) @0.59; astatc-nfl-was-jax-2027-0 |
| nfl | FOOTBALL_PLAYER_PASSING_TOUCHDOWNS | OTHER/UNKNOWN | 16 | Will Trevor Lawrence record 1+ passing touchdowns? | 1 | astatc-nfl-was-jax-2027-01-02-ptd-trelaw-gte1 (team 62) @0.82; astatc-nfl-was-jax-2027-01- |
| nfl | FOOTBALL_PLAYER_PASSING_YARDS | OTHER/UNKNOWN | 36 | Will Jayden Daniels record 125+ passing yards? | 125 | astatc-nfl-was-jax-2027-01-02-pyd-jaydan-gte125 (team 79) @0.95; astatc-nfl-was-jax-2027-0 |
| nfl | FOOTBALL_PLAYER_RECEIVING_YARDS | OTHER/UNKNOWN | 197 | Will Noah Gray record 15+ receiving yards? | 15 | astatc-nfl-kc-lac-2027-01-02-recyd-noagra-gte15 (team 63) @0.49; astatc-nfl-kc-lac-2027-01 |
| nfl | FOOTBALL_PLAYER_RECEPTIONS | OTHER/UNKNOWN | 128 | Will Josh Cameron record 1+ receptions? | 1 | astatc-nfl-was-jax-2027-01-02-rec-joscam-gte1 (team 62) @0.77; astatc-nfl-was-jax-2027-01- |
| nfl | FOOTBALL_PLAYER_RUSHING_ATTEMPTS | OTHER/UNKNOWN | 33 | Will J.K. Dobbins record 4+ rushing attempts? | 4 | astatc-nfl-was-jax-2027-01-02-ratt-jdob-gte4 (team 62) @0.64; astatc-nfl-was-jax-2027-01-0 |
| nfl | FOOTBALL_PLAYER_RUSHING_YARDS | OTHER/UNKNOWN | 96 | Will Jayden Daniels record 30+ rushing yards? | 30 | astatc-nfl-was-jax-2027-01-02-ryd-jaydan-gte30 (team 79) @0.49; astatc-nfl-was-jax-2027-01 |
| nfl | FOOTBALL_PLAYER_SCRIMMAGE_YARDS | OTHER/UNKNOWN | 3 | Will Kenneth Walker record 80+ scrimmage yards? | 80 | astatc-nfl-kc-lac-2027-01-02-scrim-kenwal-gte80 (team 63) @0.65; astatc-nfl-kc-lac-2027-01 |
| nfl | FOOTBALL_PLAYER_TEAM_FIRST_TOUCHDOWN | OTHER/UNKNOWN | 50 | Will Jacory Croskey-Merritt score the first Washington Comma |  | astatc-nfl-was-jax-2027-01-02-tftd-was-jacomer (team 79) @0.16; astatc-nfl-was-jax-2027-01 |
| nfl | FOOTBALL_PLAYER_TOUCHDOWNS | OTHER/UNKNOWN | 86 | Will Bhayshul Tuten record 1+ touchdowns? | 1 | astatc-nfl-was-jax-2027-01-02-td-bhatut-gte1 (team 62) @0.51; astatc-nfl-was-jax-2027-01-0 |
| nfl | FOOTBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 62 | Will the Washington Commanders cover 4.5 vs the Jacksonville | 4.5 | asc-nfl-was-jax-2027-01-02-1h-pos-4pt5 (team 79) @0.52; asc-nfl-was-jax-2027-01-02-1h-pos- |
| nfl | FOOTBALL_TEAM_FIRST_HALF_TOTAL | TEAM_TOTAL/FIRST_HALF | 32 | Will Washington Commanders score more than 7.5 points in the | 7.5 | tsc-nfl-was-jax-2027-01-02-tt1h-was-7pt5 (team 79) @0.49; tsc-nfl-was-jax-2027-01-02-tt1h- |
| nfl | FOOTBALL_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 6 | Will Jacksonville Jaguars win the first half? |  | atc-nfl-was-jax-2027-01-02-winner-1h-jax (team 62) @0.61; atc-nfl-was-jax-2027-01-02-winne |
| nfl | FOOTBALL_TEAM_FIRST_QUARTER_SPREAD | SPREAD/FIRST_QUARTER | 10 | Will the Washington Commanders cover 0.5 vs the Jacksonville | 0.5 | asc-nfl-was-jax-2027-01-02-1q-pos-0pt5 (team 79) @0.44; asc-nfl-was-jax-2027-01-02-1q-pos- |
| nfl | FOOTBALL_TEAM_FIRST_QUARTER_WINNER | WINNER/FIRST_QUARTER | 6 | Will Jacksonville Jaguars win the first quarter? |  | atc-nfl-was-jax-2027-01-02-winner-1q-jax (team 62) @0.48; atc-nfl-was-jax-2027-01-02-winne |
| nfl | FOOTBALL_TEAM_FOURTH_QUARTER_SPREAD | SPREAD/FOURTH_QUARTER | 10 | Will the Washington Commanders cover 1.5 vs the Jacksonville | 1.5 | asc-nfl-was-jax-2027-01-02-4q-pos-1pt5 (team 79) @0.50; asc-nfl-was-jax-2027-01-02-4q-pos- |
| nfl | FOOTBALL_TEAM_FOURTH_QUARTER_WINNER | WINNER/FOURTH_QUARTER | 6 | Will Jacksonville Jaguars win the fourth quarter? |  | atc-nfl-was-jax-2027-01-02-winner-4q-jax (team 62) @0.48; atc-nfl-was-jax-2027-01-02-winne |
| nfl | FOOTBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 82 | Will the Washington Commanders cover 6.5 vs the Jacksonville | 6.5 | asc-nfl-was-jax-2027-01-02-pos-6pt5 (team 79) @0.48; asc-nfl-was-jax-2027-01-02-pos-6pt5 ( |
| nfl | FOOTBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 58 | Will the total in WAS Commanders vs. JAC Jaguars be more tha | 43.5 | tsc-nfl-was-jax-2027-01-02-total-43pt5 @0.49; tsc-nfl-was-jax-2027-01-02-total-43pt5 @0.50 |
| nfl | FOOTBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 15 | Who will win in the upcoming football event Washington Comma |  | aec-nfl-was-jax-2027-01-02 (team 79) @0.27; aec-nfl-was-jax-2027-01-02 (team 62) @0.27 |
| nfl | FOOTBALL_TEAM_POINTS_FULL_GAME_TOTAL | TEAM_TOTAL/FULL_GAME | 68 | Will Washington Commanders score more than 17.5 points in WA | 17.5 | tsc-nfl-was-jax-2027-01-02-tt-was-17pt5 (team 79) @0.49; tsc-nfl-was-jax-2027-01-02-tt-was |
| nfl | FOOTBALL_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 62 | Will the Washington Commanders cover 3.5 vs the Jacksonville | 3.5 | asc-nfl-was-jax-2027-01-02-2h-pos-3pt5 (team 79) @0.51; asc-nfl-was-jax-2027-01-02-2h-pos- |
| nfl | FOOTBALL_TEAM_SECOND_HALF_TOTAL | TEAM_TOTAL/SECOND_HALF | 32 | Will Washington Commanders score more than 8.5 points in the | 8.5 | tsc-nfl-was-jax-2027-01-02-tt2h-was-8pt5 (team 79) @0.50; tsc-nfl-was-jax-2027-01-02-tt2h- |
| nfl | FOOTBALL_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 6 | Will Jacksonville Jaguars win the second half? |  | atc-nfl-was-jax-2027-01-02-winner-2h-jax (team 62) @0.59; atc-nfl-was-jax-2027-01-02-winne |
| nfl | FOOTBALL_TEAM_SECOND_QUARTER_SPREAD | SPREAD/SECOND_QUARTER | 10 | Will the Washington Commanders cover 2.5 vs the Jacksonville | 2.5 | asc-nfl-was-jax-2027-01-02-2q-pos-2pt5 (team 79) @0.46; asc-nfl-was-jax-2027-01-02-2q-pos- |
| nfl | FOOTBALL_TEAM_SECOND_QUARTER_WINNER | WINNER/SECOND_QUARTER | 6 | Will Jacksonville Jaguars win the second quarter? |  | atc-nfl-was-jax-2027-01-02-winner-2q-jax (team 62) @0.53; atc-nfl-was-jax-2027-01-02-winne |
| nfl | FOOTBALL_TEAM_THIRD_QUARTER_SPREAD | SPREAD/THIRD_QUARTER | 10 | Will the Washington Commanders cover 1.5 vs the Jacksonville | 1.5 | asc-nfl-was-jax-2027-01-02-3q-pos-1pt5 (team 79) @0.50; asc-nfl-was-jax-2027-01-02-3q-pos- |
| nfl | FOOTBALL_TEAM_THIRD_QUARTER_WINNER | WINNER/THIRD_QUARTER | 6 | Will Jacksonville Jaguars win the third quarter? |  | atc-nfl-was-jax-2027-01-02-winner-3q-jax (team 62) @0.48; atc-nfl-was-jax-2027-01-02-winne |
| nfl | FOOTBALL_TEAM_TOTAL_FIELD_GOALS_MADE | OTHER/UNKNOWN | 12 | Team Total Field Goals Made: Over 0.5 | 0.5 | astatc-nfl-was-jax-2027-01-02-tfg-jax-0pt5 (team 62) @0.79; astatc-nfl-was-jax-2027-01-02- |
| nfl | FOOTBALL_TEAM_TOTAL_OFFENSIVE_YARDS | OTHER/UNKNOWN | 12 | Team Total Offensive Yards: Over 250.5 | 250.5 | astatc-nfl-was-jax-2027-01-02-toyd-jax-250pt5 (team 62) @0.83; astatc-nfl-was-jax-2027-01- |
| nfl | FOOTBALL_TEAM_TOTAL_TOUCHDOWNS | OTHER/UNKNOWN | 12 | Team Total Touchdowns: Over 1.5 | 1.5 | astatc-nfl-was-jax-2027-01-02-ttds-was-1pt5 (team 79) @0.59; astatc-nfl-was-jax-2027-01-02 |
| cs2 | ESPORTS_MAP_WINNER_1 | WINNER/MAP_1 | 11 | Will Chinggis Warriors win Map 1 vs Avengers? |  | astatc-cs2-cw-ave-2027-01-02-map1 (team 28379) @0.47; astatc-cs2-cw-ave-2027-01-02-map1 (t |
| cs2 | ESPORTS_MAP_WINNER_2 | WINNER/MAP_2 | 11 | Will Chinggis Warriors win Map 2 vs Avengers? |  | astatc-cs2-cw-ave-2027-01-02-map2 (team 28379) @0.45; astatc-cs2-cw-ave-2027-01-02-map2 (t |
| cs2 | ESPORTS_MATCH_WINNER | WINNER/MATCH | 17 | Who will win in the upcoming esports event Chinggis Warriors |  | aec-cs2-cw-ave-2027-01-02 (team 28379) @0.50; aec-cs2-cw-ave-2027-01-02 (team 49561) @0.54 |
| cs2 | ESPORTS_SERIES_MAP_HANDICAP | SPREAD/SERIES | 3 | Will the Inner Circle Esports cover -1.5 vs the Movistar KOI | -1.5 | asc-cs2-ice-koi-2027-01-02-hcap-neg-1pt5 (team 5170) @0.08; asc-cs2-ice-koi-2027-01-02-hca |
| cs2 | ESPORTS_SERIES_TOTAL_MAPS | TOTAL/SERIES | 3 | Will the total in Inner Circle Esports vs. Movistar KOI be m | 2.5 | tsc-cs2-ice-koi-2027-01-02-tot-2pt5 @0.41; tsc-cs2-ice-koi-2027-01-02-tot-2pt5 @0.54 |
| epl | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 8 | Will both teams score in the match between Leeds United FC a | 1 | astatc-epl-lee-eve-2027-01-01-btts @0.49; astatc-epl-lee-eve-2027-01-01-btts @0.50 |
| epl | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 128 | Will LEE vs EVE finish LEE wins 2-0? |  | astatc-epl-lee-eve-2027-01-01-es-2-0 @0.10; astatc-epl-lee-eve-2027-01-01-es-2-0 @0.11 |
| epl | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 8 | Will both teams score in the first half between Leeds United | 1 | astatc-epl-lee-eve-2027-01-01-fh-btts @0.16; astatc-epl-lee-eve-2027-01-01-fh-btts @0.18 |
| epl | SOCCER_GAME_FIRST_HALF_EXACT_SCORE | OTHER/UNKNOWN | 72 | Will LEE vs EVE be Draw 1-1 at halftime? |  | astatc-epl-lee-eve-2027-01-01-fh-es-1-1 @0.07; astatc-epl-lee-eve-2027-01-01-fh-es-1-1 @0. |
| epl | SOCCER_GAME_FIRST_HALF_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 24 | Will None be the first to score a goal in the first half on  |  | astatc-epl-lee-eve-2027-01-01-fh-ftts-none @0.16; astatc-epl-lee-eve-2027-01-01-fh-ftts-no |
| epl | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 24 | Will AFC Bournemouth be the first to score a goal on 2027-01 |  | astatc-epl-bor-ast-2027-01-02-ftts-bor (team 2685) @0.49; astatc-epl-bor-ast-2027-01-02-ft |
| epl | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 8 | Will both teams score in the second half between Leeds Unite | 1 | astatc-epl-lee-eve-2027-01-01-sh-btts @0.22; astatc-epl-lee-eve-2027-01-01-sh-btts @0.25 |
| epl | SOCCER_GAME_SECOND_HALF_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 24 | Will None be the first to score a goal in the second half on |  | astatc-epl-lee-eve-2027-01-01-sh-ftts-none @0.12; astatc-epl-lee-eve-2027-01-01-sh-ftts-no |
| epl | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 56 | Will LEE vs EVE's corners be above 9.5 on Jan 1, 2027? | 9.5 | astatc-epl-lee-eve-2027-01-01-cor-all-gt9pt5 @0.48; astatc-epl-lee-eve-2027-01-01-cor-all- |
| epl | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 105 | Will Kiernan Dewsbury Hall record at least 3 goals in LEE vs | 3 | astatc-epl-lee-eve-2027-01-01-g-eplkiehal-gte3 (team 2690) @0.02; astatc-epl-lee-eve-2027- |
| epl | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 32 | Will the Leeds United FC cover -1.5 vs the Everton FC in LEE | -1.5 | asc-epl-lee-eve-2027-01-01-fh-neg-1pt5 (team 2716) @0.11; asc-epl-lee-eve-2027-01-01-fh-ne |
| epl | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 40 | Will the total in LEE vs EVE be more than 0.5? | 0.5 | tsc-epl-lee-eve-2027-01-01-fh-0pt5 @0.66; tsc-epl-lee-eve-2027-01-01-fh-0pt5 @0.67 |
| epl | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 24 | Will LEE vs EVE be tied at halftime? |  | atc-epl-lee-eve-2027-01-01-fh-draw @0.43; atc-epl-lee-eve-2027-01-01-fh-draw @0.44 |
| epl | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 36 | Will the Leeds United FC cover -1.5 vs the Everton FC in LEE | -1.5 | asc-epl-lee-eve-2027-01-01-neg-1pt5 (team 2716) @0.26; asc-epl-lee-eve-2027-01-01-neg-1pt5 |
| epl | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 48 | Will the total in LEE vs EVE be more than 2.5? | 2.5 | tsc-epl-lee-eve-2027-01-01-2pt5 @0.44; tsc-epl-lee-eve-2027-01-01-2pt5 @0.45 |
| epl | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 60 | Will Leeds United FC win against Everton FC in the Premier L |  | atc-epl-lee-eve-2027-01-01-lee (team 2716) @0.52; atc-epl-lee-eve-2027-01-01-lee (team 271 |
| epl | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 32 | Will the Leeds United FC cover -1.5 vs the Everton FC in LEE | -1.5 | asc-epl-lee-eve-2027-01-01-sh-neg-1pt5 (team 2716) @0.17; asc-epl-lee-eve-2027-01-01-sh-ne |
| epl | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 40 | Will the total in LEE vs EVE be more than 1.5? | 1.5 | tsc-epl-lee-eve-2027-01-01-sh-1pt5 @0.40; tsc-epl-lee-eve-2027-01-01-sh-1pt5 @0.41 |
| epl | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 24 | Will Leeds United FC win the second half against Everton FC? |  | atc-epl-lee-eve-2027-01-01-sh-lee (team 2716) @0.40; atc-epl-lee-eve-2027-01-01-sh-lee (te |
| epl | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 48 | Will Leeds United FC score more than 2.5 goals in 90 minutes | 2.5 | tsc-epl-lee-eve-2027-01-01-ttg-lee-2pt5 (team 2716) @0.21; tsc-epl-lee-eve-2027-01-01-ttg- |
| epl | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 32 | Will Nottingham Forest FC score more than 0.5 goals in the f | 0.5 | tsc-epl-not-ful-2027-01-02-ttg-fh-not-0pt5 (team 2718) @0.49; tsc-epl-not-ful-2027-01-02-t |
| laliga | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 4 | Will both teams score in the match between Rayo Vallecano de | 1 | astatc-lal-ray-atm-2027-01-02-btts @0.55; astatc-lal-ray-atm-2027-01-02-btts @0.56 |
| laliga | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 64 | Will RAY vs ATM finish RAY wins 3-0? |  | astatc-lal-ray-atm-2027-01-02-es-3-0 @0.01; astatc-lal-ray-atm-2027-01-02-es-3-0 |
| laliga | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 4 | Will both teams score in the first half between Rayo Valleca | 1 | astatc-lal-ray-atm-2027-01-02-fh-btts @0.20; astatc-lal-ray-atm-2027-01-02-fh-btts @0.22 |
| laliga | SOCCER_GAME_FIRST_HALF_EXACT_SCORE | OTHER/UNKNOWN | 36 | Will RAY vs ATM be ATM wins 2-1 at halftime? |  | astatc-lal-ray-atm-2027-01-02-fh-es-1-2 @0.03; astatc-lal-ray-atm-2027-01-02-fh-es-1-2 @0. |
| laliga | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 12 | Will None be the first to score a goal on 2027-01-02 8:00AM  |  | astatc-lal-ray-atm-2027-01-02-ftts-none @0.04; astatc-lal-ray-atm-2027-01-02-ftts-none @0. |
| laliga | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 4 | Will both teams score in the second half between Rayo Vallec | 1 | astatc-lal-ray-atm-2027-01-02-sh-btts @0.27; astatc-lal-ray-atm-2027-01-02-sh-btts @0.30 |
| laliga | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 28 | Will RAY vs ATM's corners be above 10.5 on Jan 2, 2027? | 10.5 | astatc-lal-ray-atm-2027-01-02-cor-all-gt10pt5 @0.46; astatc-lal-ray-atm-2027-01-02-cor-all |
| laliga | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 48 | Will Giuliano Simeone record at least 1 goals in RAY vs ATM? | 1 | astatc-lal-ray-atm-2027-01-02-g-lalgiusim-gte1 (team 3440) @0.09; astatc-lal-ray-atm-2027- |
| laliga | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 16 | Will the Rayo Vallecano de Madrid cover 1.5 vs the Club Atle | 1.5 | asc-lal-ray-atm-2027-01-02-fh-pos-1pt5 (team 3448) @0.85; asc-lal-ray-atm-2027-01-02-fh-po |
| laliga | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 20 | Will the total in RAY vs ATM be more than 1.5? | 1.5 | tsc-lal-ray-atm-2027-01-02-fh-1pt5 @0.36; tsc-lal-ray-atm-2027-01-02-fh-1pt5 @0.38 |
| laliga | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 12 | Will RAY vs ATM be tied at halftime? |  | atc-lal-ray-atm-2027-01-02-fh-draw @0.39; atc-lal-ray-atm-2027-01-02-fh-draw @0.40 |
| laliga | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 18 | Will the Rayo Vallecano de Madrid cover 1.5 vs the Club Atle | 1.5 | asc-lal-ray-atm-2027-01-02-pos-1pt5 (team 3448) @0.67; asc-lal-ray-atm-2027-01-02-pos-1pt5 |
| laliga | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 24 | Will the total in RAY vs ATM be more than 2.5? | 2.5 | tsc-lal-ray-atm-2027-01-02-2pt5 @0.55; tsc-lal-ray-atm-2027-01-02-2pt5 @0.56 |
| laliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 39 | Will Rayo Vallecano de Madrid win against Club Atletico de M |  | atc-lal-ray-atm-2027-01-02-ray (team 3448) @0.18; atc-lal-ray-atm-2027-01-02-ray (team 344 |
| laliga | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 16 | Will the Rayo Vallecano de Madrid cover 1.5 vs the Club Atle | 1.5 | asc-lal-ray-atm-2027-01-02-sh-pos-1pt5 (team 3448) @0.80; asc-lal-ray-atm-2027-01-02-sh-po |
| laliga | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 20 | Will the total in RAY vs ATM be more than 1.5? | 1.5 | tsc-lal-ray-atm-2027-01-02-sh-1pt5 @0.46; tsc-lal-ray-atm-2027-01-02-sh-1pt5 @0.50 |
| laliga | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 12 | Will Club Atletico de Madrid win the second half against Ray |  | atc-lal-ray-atm-2027-01-02-sh-atm (team 3440) @0.45; atc-lal-ray-atm-2027-01-02-sh-atm (te |
| laliga | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 24 | Will Club Atletico de Madrid score more than 0.5 goals in 90 | 0.5 | tsc-lal-ray-atm-2027-01-02-ttg-atm-0pt5 (team 3440) @0.84; tsc-lal-ray-atm-2027-01-02-ttg- |
| laliga | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 16 | Will Rayo Vallecano de Madrid score more than 0.5 goals in t | 0.5 | tsc-lal-ray-atm-2027-01-02-ttg-fh-ray-0pt5 (team 3448) @0.34; tsc-lal-ray-atm-2027-01-02-t |
| bundesliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 18 | Will BV Borussia 09 Dortmund win against 1. FSV Mainz 05 in  |  | atc-bun-bvb-mai-2027-01-08-bvb (team 3406) @0.58; atc-bun-bvb-mai-2027-01-08-bvb (team 340 |
| seriea | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the match between Cagliari Calcio a | 1 | astatc-sea-cag-gen-2027-01-02-btts @0.47; astatc-sea-cag-gen-2027-01-02-btts @0.48 |
| seriea | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 80 | Will CAG vs GEN finish CAG wins 1-0? |  | astatc-sea-cag-gen-2027-01-02-es-1-0 @0.11; astatc-sea-cag-gen-2027-01-02-es-1-0 @0.12 |
| seriea | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the first half between Cagliari Cal | 1 | astatc-sea-cag-gen-2027-01-02-fh-btts @0.16; astatc-sea-cag-gen-2027-01-02-fh-btts @0.17 |
| seriea | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 15 | Will Cagliari Calcio be the first to score a goal on 2027-01 |  | astatc-sea-cag-gen-2027-01-02-ftts-cag (team 3434) @0.43; astatc-sea-cag-gen-2027-01-02-ft |
| seriea | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the second half between Cagliari Ca | 1 | astatc-sea-cag-gen-2027-01-02-sh-btts @0.21; astatc-sea-cag-gen-2027-01-02-sh-btts @0.25 |
| seriea | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 35 | Will FIO vs LAZ's corners be above 9.5 on Jan 2, 2027? | 9.5 | astatc-sea-fio-laz-2027-01-02-cor-all-gt9pt5 @0.51; astatc-sea-fio-laz-2027-01-02-cor-all- |
| seriea | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 24 | Will Milutin Osmajic record at least 2 goals in CAG vs GEN? | 2 | astatc-sea-cag-gen-2027-01-02-g-milosm-gte2 (team 3428) @0.05; astatc-sea-cag-gen-2027-01- |
| seriea | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 20 | Will the Cagliari Calcio cover -1.5 vs the Genoa CFC in CAG  | -1.5 | asc-sea-cag-gen-2027-01-02-fh-neg-1pt5 (team 3434) @0.05; asc-sea-cag-gen-2027-01-02-fh-ne |
| seriea | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 25 | Will the total in CAG vs GEN be more than 0.5? | 0.5 | tsc-sea-cag-gen-2027-01-02-fh-0pt5 @0.63; tsc-sea-cag-gen-2027-01-02-fh-0pt5 @0.64 |
| seriea | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 15 | Will Genoa CFC lead Cagliari Calcio at halftime? |  | atc-sea-cag-gen-2027-01-02-fh-gen (team 3428) @0.25; atc-sea-cag-gen-2027-01-02-fh-gen (te |
| seriea | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 20 | Will the Cagliari Calcio cover -1.5 vs the Genoa CFC in CAG  | -1.5 | asc-sea-cag-gen-2027-01-02-neg-1pt5 (team 3434) @0.13; asc-sea-cag-gen-2027-01-02-neg-1pt5 |
| seriea | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 30 | Will the total in CAG vs GEN be more than 2.5? | 2.5 | tsc-sea-cag-gen-2027-01-02-2pt5 @0.38; tsc-sea-cag-gen-2027-01-02-2pt5 @0.39 |
| seriea | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 63 | Will Cagliari Calcio win against Genoa CFC in the Serie A ma |  | atc-sea-cag-gen-2027-01-02-cag (team 3434) @0.34; atc-sea-cag-gen-2027-01-02-cag (team 343 |
| seriea | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 20 | Will the Cagliari Calcio cover -1.5 vs the Genoa CFC in CAG  | -1.5 | asc-sea-cag-gen-2027-01-02-sh-neg-1pt5 (team 3434) @0.06; asc-sea-cag-gen-2027-01-02-sh-ne |
| seriea | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 25 | Will the total in CAG vs GEN be more than 1.5? | 1.5 | tsc-sea-cag-gen-2027-01-02-sh-1pt5 @0.33; tsc-sea-cag-gen-2027-01-02-sh-1pt5 @0.39 |
| seriea | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 15 | Will the second half of CAG vs GEN be a draw? |  | atc-sea-cag-gen-2027-01-02-sh-draw @0.37; atc-sea-cag-gen-2027-01-02-sh-draw @0.43 |
| seriea | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 30 | Will Genoa CFC score more than 0.5 goals in 90 minutes plus  | 0.5 | tsc-sea-cag-gen-2027-01-02-ttg-gen-0pt5 (team 3428) @0.66; tsc-sea-cag-gen-2027-01-02-ttg- |
| seriea | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 20 | Will Frosinone Calcio score more than 0.5 goals in the first | 0.5 | tsc-sea-rom-fro-2027-01-02-ttg-fh-fro-0pt5 (team 7140) @0.46; tsc-sea-rom-fro-2027-01-02-t |
| ligue1 | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the match between Stade Brestois 29 | 1 | astatc-lg1-sbr-olm-2027-01-02-btts @0.61; astatc-lg1-sbr-olm-2027-01-02-btts @0.62 |
| ligue1 | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 80 | Will SBR vs OLM finish Draw 0-0? |  | astatc-lg1-sbr-olm-2027-01-02-es-0-0 @0.05; astatc-lg1-sbr-olm-2027-01-02-es-0-0 @0.06 |
| ligue1 | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the first half between Stade Bresto | 1 | astatc-lg1-sbr-olm-2027-01-02-fh-btts @0.23; astatc-lg1-sbr-olm-2027-01-02-fh-btts @0.25 |
| ligue1 | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 15 | Will Stade Brestois 29 be the first to score a goal on 2027- |  | astatc-lg1-sbr-olm-2027-01-02-ftts-sbr (team 25614) @0.43; astatc-lg1-sbr-olm-2027-01-02-f |
| ligue1 | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 5 | Will both teams score in the second half between Stade Brest | 1 | astatc-lg1-sbr-olm-2027-01-02-sh-btts @0.29; astatc-lg1-sbr-olm-2027-01-02-sh-btts @0.35 |
| ligue1 | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 35 | Will ASM vs OGC's corners be above 9.5 on Jan 2, 2027? | 9.5 | astatc-lg1-asm-ogc-2027-01-02-cor-all-gt9pt5 @0.46; astatc-lg1-asm-ogc-2027-01-02-cor-all- |
| ligue1 | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 12 | Will Ludovic Ajorque record at least 3 goals in SBR vs OLM? | 3 | astatc-lg1-sbr-olm-2027-01-02-g-lg1ludajo-gte3 (team 25614); astatc-lg1-sbr-olm-2027-01-02 |
| ligue1 | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 20 | Will the Stade Brestois 29 cover 1.5 vs the Olympique de Mar | 1.5 | asc-lg1-sbr-olm-2027-01-02-fh-pos-1pt5 (team 25614) @0.91; asc-lg1-sbr-olm-2027-01-02-fh-p |
| ligue1 | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 25 | Will the total in SBR vs OLM be more than 1.5? | 1.5 | tsc-lg1-sbr-olm-2027-01-02-fh-1pt5 @0.38; tsc-lg1-sbr-olm-2027-01-02-fh-1pt5 @0.39 |
| ligue1 | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 15 | Will Stade Brestois 29 lead Olympique de Marseille at halfti |  | atc-lg1-sbr-olm-2027-01-02-fh-sbr (team 25614) @0.28; atc-lg1-sbr-olm-2027-01-02-fh-sbr (t |
| ligue1 | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 20 | Will the Stade Brestois 29 cover 1.5 vs the Olympique de Mar | 1.5 | asc-lg1-sbr-olm-2027-01-02-pos-1pt5 (team 25614) @0.81; asc-lg1-sbr-olm-2027-01-02-pos-1pt |
| ligue1 | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 30 | Will the total in SBR vs OLM be more than 2.5? | 2.5 | tsc-lg1-sbr-olm-2027-01-02-2pt5 @0.57; tsc-lg1-sbr-olm-2027-01-02-2pt5 @0.58 |
| ligue1 | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 27 | Will Stade Brestois 29 win against Olympique de Marseille in |  | atc-lg1-sbr-olm-2027-01-02-sbr (team 25614) @0.34; atc-lg1-sbr-olm-2027-01-02-sbr (team 25 |
| ligue1 | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 20 | Will the Stade Brestois 29 cover -1.5 vs the Olympique de Ma | -1.5 | asc-lg1-sbr-olm-2027-01-02-sh-neg-1pt5 (team 25614) @0.14; asc-lg1-sbr-olm-2027-01-02-sh-n |
| ligue1 | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 25 | Will the total in SBR vs OLM be more than 1.5? | 1.5 | tsc-lg1-sbr-olm-2027-01-02-sh-1pt5 @0.47; tsc-lg1-sbr-olm-2027-01-02-sh-1pt5 @0.53 |
| ligue1 | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 15 | Will Olympique de Marseille win the second half against Stad |  | atc-lg1-sbr-olm-2027-01-02-sh-olm (team 25600) @0.31; atc-lg1-sbr-olm-2027-01-02-sh-olm (t |
| ligue1 | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 30 | Will Stade Brestois 29 score more than 2.5 goals in 90 minut | 2.5 | tsc-lg1-sbr-olm-2027-01-02-ttg-sbr-2pt5 (team 25614) @0.16; tsc-lg1-sbr-olm-2027-01-02-ttg |
| ligue1 | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 20 | Will Olympique de Marseille score more than 0.5 goals in the | 0.5 | tsc-lg1-sbr-olm-2027-01-02-ttg-fh-olm-0pt5 (team 25600) @0.47; tsc-lg1-sbr-olm-2027-01-02- |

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
| itfme | ITF Mens | True |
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
| t20iwcr | T20 Intl (W) | True |
| odiwcr | ODI Intl (W) | True |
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
| atp | ATP | True |
| wta | WTA | True |
| atpdb | ATP Doubles | True |
| bmwpgach | BMW PGA Championship | True |
| uaepl | UAE Pro League | True |
| wtadb | WTA Doubles | True |
| euromast | European Masters | True |
| fmcham | FM Championship | True |
| iris | Irish Open | True |
| britmast | British Masters | True |
| itfwo | ITF Womens | True |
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
| utr | UTR | True |
| cmpcup | Campeones Cup | True |
| odicr | ODI (M) | True |
| nbl | Australia NBL | True |
| nwarkach | NW Arkansas Championship | True |
| defran | Open de France | True |
| dubadese | Dubai Desert Classic | True |
| polandmasters | Poland Masters | True |
| liv | LIV Golf | True |
| lpga | LPGA | True |
| dpwt | DP World Tour | True |
| natichil | Nationwide Children's Hospital Championship | True |
| pureinsu | Pure Insurance Championship | True |
| biltcham | Biltmore Championship Asheville | True |
| acb | Spain Liga ACB | True |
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
| daviscup | Davis Cup | True |
| lavercup | Laver Cup | True |
| t20icr | T20 Intl (M) | True |
| sent | The Sentry | True |
| buttberm | Butterfield Bermuda Championship | True |
| lottcham | LOTTE Championship | True |
| lehivall | Lehigh Valley Classic | True |
| cnl | CONCACAF Nations League | True |
| mitselec | Mitsubishi Electric Championship | True |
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
| jpbl | Japan B.League Premier | True |
| slb | British Super League Basketball | True |
| ita2 | Italian Serie A2 | True |
| autbl | Austrian Superliga | True |
| fic | FIFA Intercontinental Cup | True |
| uslcp | USL Cup | True |
| afcq | Africa Cup of Nations Qualification | True |
| mls | MLS | True |
| czcup | Czech Cup | True |
| nrl | NRL | True |
| nrlw | NRLW | True |
| superleague | Super League | True |
| urc | United Rugby Championship | True |
| bolcup | Copa Bolivia | True |
| bmwladic | BMW Ladies Championship | True |
| bjkcup | Billie Jean King Cup | True |
| svk2 | Slovak 2. Liga | True |
| prem | PREM Rugby | True |
| top14 | TOP 14 | True |
| liiga | Liiga | True |
| sixkings | Six Kings Slam | True |
| arfa | Torneo Regional Federal Amateur | False |
| urupda | Uruguay Primera Divisional C | False |
| nscup | North of Scotland Cup | False |
| amerexpr | The American Express | True |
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
| golfchan | Optum Golf Channel Games | True |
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
| bskt3x3 | BSKT Cup 3x3 | True |
| acw | Astra Cup Women | True |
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
| masttour | Masters Tournament | True |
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
| sonycham | Sony Championship Hawaii | True |
| maur | Mauritius Open | True |
| bahagrea | Bahamas Great Abaco Classic | True |
| aust | Australian Open | True |
| nedbgolf | Nedbank Golf Challenge | True |
| ausodc | Australia One-Day Cup | True |
| sheffield | Sheffield Shield | True |
| plunket | Plunket Shield | True |
| fide | FIDE | True |
| bahagolf | Bahamas Golf Classic | True |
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
| tgl | TGL | True |
| bahrcham | Bahrain Championship | True |
