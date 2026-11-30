# Polymarket US discovery 2026-11-30T21:17:40+00:00

460 leagues listed.

| Sport | Slug | Listed | Events | Next 36h | Main lines to record (next 36h) | Unclassified types | Note |
|---|---|---|---|---|---|---|---|
| mlb | mlb | yes | 0 | 0 | 0 | - | candidates: mlb |
| nba | nba | yes | 80 | 15 | 397 | BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS, BASKETBALL_PLAYER_POINTS, BASKETBALL_PLAYER_REBOUNDS, BASKETBALL_TEAM_TOTAL_POINTS, BASKETBALL_PLAYER_ASSISTS, BASKETBALL_TEAM_TOTAL_POINTS_FIRST_HALF, BASKETBALL_PLAYER_THREES, BASKETBALL_PLAYER_DOUBLE_DOUBLE, BASKETBALL_PLAYER_STEALS, BASKETBALL_GAME_RACE_TO_POINTS, BASKETBALL_PLAYER_BLOCKS, BASKETBALL_TEAM_TOTAL_POINTS_SECOND_HALF, BASKETBALL_PLAYER_TRIPLE_DOUBLE, BASKETBALL_GAME_WINNING_MARGIN, BASKETBALL_GAME_OVERTIME |  |
| ncaab | cbb | yes | 564 | 62 | 157 | BASKETBALL_GAME_RACE_TO_POINTS, BASKETBALL_TEAM_TOTAL_POINTS |  |
| nhl | nhl | yes | 33 | 14 | 294 | HOCKEY_TEAM_TOTAL_GOALS, HOCKEY_TEAM_SAVES, HOCKEY_PLAYER_POINTS, HOCKEY_PLAYER_ASSISTS, HOCKEY_PLAYER_GOALS, HOCKEY_GAME_OVERTIME |  |
| nfl | nfl | yes | 30 | 1 | 7 | FOOTBALL_GAME_FIRST_SCORE, FOOTBALL_GAME_FIRST_TOUCHDOWN, FOOTBALL_GAME_DOUBLE_RESULT, FOOTBALL_GAME_EXACT_MARGIN, FOOTBALL_GAME_RACE_TO_POINTS, FOOTBALL_GAME_TOTAL_TWO_POINT_CONVERSIONS, FOOTBALL_GAME_TOTAL_DEFENSIVE_SPECIAL_TEAMS_TOUCHDOWNS, FOOTBALL_PLAYER_FIRST_TOUCHDOWN, FOOTBALL_PLAYER_FANTASY_POINTS_PPR, FOOTBALL_PLAYER_INTERCEPTIONS_THROWN, FOOTBALL_PLAYER_LONGEST_RECEPTION, FOOTBALL_PLAYER_MOST_PASSING_YARDS, FOOTBALL_GAME_OVERTIME, FOOTBALL_PLAYER_PASSING_ATTEMPTS, FOOTBALL_PLAYER_PASSING_COMPLETIONS, FOOTBALL_PLAYER_PASSING_TOUCHDOWNS, FOOTBALL_PLAYER_PASSING_YARDS, FOOTBALL_PLAYER_RUSHING_ATTEMPTS, FOOTBALL_PLAYER_RECEPTIONS, FOOTBALL_PLAYER_RECEIVING_YARDS, FOOTBALL_PLAYER_RUSHING_YARDS, FOOTBALL_GAME_SAFETY, FOOTBALL_PLAYER_SCRIMMAGE_YARDS, FOOTBALL_PLAYER_TOUCHDOWNS, FOOTBALL_TEAM_TOTAL_FIELD_GOALS_MADE, FOOTBALL_PLAYER_TEAM_FIRST_TOUCHDOWN, FOOTBALL_TEAM_TOTAL_OFFENSIVE_YARDS, FOOTBALL_TEAM_TOTAL_TOUCHDOWNS |  |
| cs2 | cs2 | yes | 16 | 10 | 44 | ESPORTS_GAME_PLAYER_KILLS_1, ESPORTS_GAME_PLAYER_KILLS_2, ESPORTS_PLAYER_KILLS |  |
| lol | lol | yes | 0 | 0 | 0 | - | candidates: etpl, nbasl, lol, blw, mlc, mlp, cpl, spl, egpl, sclc, kl1, cpbl, swsl, swcl, rl |
| epl | epl | yes | 20 | 1 | 12 | SOCCER_GAME_FIRST_HALF_EXACT_SCORE, SOCCER_GAME_TOTAL_CORNERS, SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF, SOCCER_GAME_EXACT_SCORE, SOCCER_GAME_FIRST_HALF_FIRST_TEAM_TO_SCORE, SOCCER_TEAM_TOTAL_GOALS, SOCCER_GAME_BTTS, SOCCER_GAME_SECOND_HALF_FIRST_TEAM_TO_SCORE, SOCCER_GAME_FIRST_TEAM_TO_SCORE, SOCCER_GAME_FIRST_HALF_BTTS, SOCCER_GAME_SECOND_HALF_BTTS, SOCCER_PLAYER_GOALS |  |
| laliga | lal | yes | 13 | 0 | 0 | - |  |
| bundesliga | bun | yes | 9 | 0 | 0 | - |  |
| seriea | sea | yes | 11 | 0 | 0 | - |  |
| ligue1 | lg1 | yes | 9 | 0 | 0 | - |  |

## Market types seen, with one example each

| Sport | Raw type | Class/segment | Count | Example question | Line | Sides |
|---|---|---|---|---|---|---|
| nba | BASKETBALL_GAME_OVERTIME | OTHER/UNKNOWN | 15 | Will DEN Nuggets vs. DET Pistons go to overtime? | 0.5 | astatc-nba-den-det-2026-11-30-ot @0.05; astatc-nba-den-det-2026-11-30-ot @0.06 |
| nba | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 435 | Will the DET Pistons reach 90 points before the DEN Nuggets? | 90 | atc-nba-den-det-2026-11-30-race90-det (team 23) @0.72; atc-nba-den-det-2026-11-30-race90-d |
| nba | BASKETBALL_GAME_WINNING_MARGIN | OTHER/UNKNOWN | 150 | Will the PHI 76ers beat the MEM Grizzlies by 1-5 points? |  | atc-nba-mem-phi-2026-12-01-wm-phi-1-5 @0.05; atc-nba-mem-phi-2026-12-01-wm-phi-1-5 @0.35 |
| nba | BASKETBALL_PLAYER_ASSISTS | OTHER/UNKNOWN | 284 | Will Daniss Jenkins record at least 2 assists in DEN Nuggets | 2 | astatc-nba-den-det-2026-11-30-ast-danjen-gte2 (team 23) @0.97; astatc-nba-den-det-2026-11- |
| nba | BASKETBALL_PLAYER_BLOCKS | OTHER/UNKNOWN | 52 | Will Ausar Thompson record at least 1 blocks in DEN Nuggets  | 1 | astatc-nba-den-det-2026-11-30-blk-austho-gte1 (team 23) @0.68; astatc-nba-den-det-2026-11- |
| nba | BASKETBALL_PLAYER_DOUBLE_DOUBLE | OTHER/UNKNOWN | 65 | Will Nikola Jokic record a double-double in DEN Nuggets vs.  |  | astatc-nba-den-det-2026-11-30-dd-nikjok (team 40) @0.77; astatc-nba-den-det-2026-11-30-dd- |
| nba | BASKETBALL_PLAYER_POINTS | OTHER/UNKNOWN | 468 | Will Alperen Sengun record at least 20 points in LA Lakers v | 20 | astatc-nba-lal-hou-2026-11-30-pts-alpsen-gte20 (team 18) @0.50; astatc-nba-lal-hou-2026-11 |
| nba | BASKETBALL_PLAYER_POINTS_REBOUNDS_ASSISTS | OTHER/UNKNOWN | 366 | Will Danny Wolf record at least 15 combined points, rebounds | 15 | astatc-nba-okc-bkn-2026-11-30-pra-danwol-gte15 (team 22) @0.50; astatc-nba-okc-bkn-2026-11 |
| nba | BASKETBALL_PLAYER_REBOUNDS | OTHER/UNKNOWN | 478 | Will Ausar Thompson record at least 2 total rebounds in DEN  | 2 | astatc-nba-den-det-2026-11-30-reb-austho-gte2 (team 23) @0.97; astatc-nba-den-det-2026-11- |
| nba | BASKETBALL_PLAYER_STEALS | OTHER/UNKNOWN | 157 | Will Ausar Thompson record at least 1 steals in DEN Nuggets  | 1 | astatc-nba-den-det-2026-11-30-stl-austho-gte1 (team 23) @0.76; astatc-nba-den-det-2026-11- |
| nba | BASKETBALL_PLAYER_THREES | OTHER/UNKNOWN | 408 | Will Jamal Murray record at least 1 three-point field goals  | 1 | astatc-nba-den-det-2026-11-30-3pm-jammur-gte1 (team 40) @0.85; astatc-nba-den-det-2026-11- |
| nba | BASKETBALL_PLAYER_TRIPLE_DOUBLE | OTHER/UNKNOWN | 13 | Will Nikola Jokic record a triple-double in DEN Nuggets vs.  |  | astatc-nba-den-det-2026-11-30-td-nikjok (team 40) @0.30; astatc-nba-den-det-2026-11-30-td- |
| nba | BASKETBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 133 | Will the DEN Nuggets cover +1.5 vs the DET Pistons in the fi | 1.5 | asc-nba-den-det-2026-11-30-fh-pos-1pt5 (team 40) @0.53; asc-nba-den-det-2026-11-30-fh-pos- |
| nba | BASKETBALL_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 119 | Will the first half total in DEN Nuggets vs. DET Pistons be  | 107.5 | tsc-nba-den-det-2026-11-30-fh-107pt5 @0.47; tsc-nba-den-det-2026-11-30-fh-107pt5 @0.48 |
| nba | BASKETBALL_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 45 | Will the DET Pistons win the first half vs the DEN Nuggets? |  | atc-nba-den-det-2026-11-30-fh-det (team 23) @0.49; atc-nba-den-det-2026-11-30-fh-det (team |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_SPREAD | SPREAD/FIRST_QUARTER | 70 | Will the DEN Nuggets cover -1.5 vs the DET Pistons in the fi | -1.5 | asc-nba-den-det-2026-11-30-q1-neg-1pt5 (team 40) @0.39; asc-nba-den-det-2026-11-30-q1-neg- |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_TOTAL | TOTAL/FIRST_QUARTER | 91 | Will the first quarter total in DEN Nuggets vs. DET Pistons  | 53.5 | tsc-nba-den-det-2026-11-30-q1-53pt5 @0.50; tsc-nba-den-det-2026-11-30-q1-53pt5 @0.51 |
| nba | BASKETBALL_TEAM_FIRST_QUARTER_WINNER | WINNER/FIRST_QUARTER | 45 | Will the DET Pistons win the first quarter vs the DEN Nugget |  | atc-nba-den-det-2026-11-30-q1-det (team 23) @0.48; atc-nba-den-det-2026-11-30-q1-det (team |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_SPREAD | SPREAD/FOURTH_QUARTER | 84 | Will the DEN Nuggets cover +2.5 vs the DET Pistons in the fo | 2.5 | asc-nba-den-det-2026-11-30-q4-pos-2pt5 (team 40) @0.59; asc-nba-den-det-2026-11-30-q4-pos- |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_TOTAL | TOTAL/FOURTH_QUARTER | 91 | Will the fourth quarter total in DEN Nuggets vs. DET Pistons | 55.5 | tsc-nba-den-det-2026-11-30-q4-55pt5 @0.48; tsc-nba-den-det-2026-11-30-q4-55pt5 @0.49 |
| nba | BASKETBALL_TEAM_FOURTH_QUARTER_WINNER | WINNER/FOURTH_QUARTER | 45 | Will the DET Pistons win the fourth quarter vs the DEN Nugge |  | atc-nba-den-det-2026-11-30-q4-det (team 23) @0.44; atc-nba-den-det-2026-11-30-q4-det (team |
| nba | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 468 | Will the DEN Nuggets cover 1.5 vs the DET Pistons in DEN Nug | 1.5 | asc-nba-den-det-2026-11-30-pos-1pt5 (team 40) @0.48; asc-nba-den-det-2026-11-30-pos-1pt5 ( |
| nba | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 427 | Will the total in DEN Nuggets vs. DET Pistons be more than 2 | 219.5 | tsc-nba-den-det-2026-11-30-219pt5 @0.49; tsc-nba-den-det-2026-11-30-219pt5 @0.50 |
| nba | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 80 | Who will win in the upcoming basketball event DEN Nuggets vs |  | aec-nba-den-det-2026-11-30 (team 40) @0.46; aec-nba-den-det-2026-11-30 (team 23) @0.47 |
| nba | BASKETBALL_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 133 | Will the DEN Nuggets cover +1.5 vs the DET Pistons in the se | 1.5 | asc-nba-den-det-2026-11-30-sh-pos-1pt5 (team 40) @0.52; asc-nba-den-det-2026-11-30-sh-pos- |
| nba | BASKETBALL_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 133 | Will the second half total in DEN Nuggets vs. DET Pistons be | 113.5 | tsc-nba-den-det-2026-11-30-sh-113pt5 @0.46; tsc-nba-den-det-2026-11-30-sh-113pt5 @0.47 |
| nba | BASKETBALL_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 45 | Will the DET Pistons win the second half vs the DEN Nuggets? |  | atc-nba-den-det-2026-11-30-sh-det (team 23) @0.46; atc-nba-den-det-2026-11-30-sh-det (team |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_SPREAD | SPREAD/SECOND_QUARTER | 84 | Will the DEN Nuggets cover +2.5 vs the DET Pistons in the se | 2.5 | asc-nba-den-det-2026-11-30-q2-pos-2pt5 (team 40) @0.55; asc-nba-den-det-2026-11-30-q2-pos- |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_TOTAL | TOTAL/SECOND_QUARTER | 91 | Will the second quarter total in DEN Nuggets vs. DET Pistons | 51.5 | tsc-nba-den-det-2026-11-30-q2-51pt5 @0.52; tsc-nba-den-det-2026-11-30-q2-51pt5 @0.53 |
| nba | BASKETBALL_TEAM_SECOND_QUARTER_WINNER | WINNER/SECOND_QUARTER | 45 | Will the DET Pistons win the second quarter vs the DEN Nugge |  | atc-nba-den-det-2026-11-30-q2-det (team 23) @0.48; atc-nba-den-det-2026-11-30-q2-det (team |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_SPREAD | SPREAD/THIRD_QUARTER | 84 | Will the DEN Nuggets cover -1.5 vs the DET Pistons in the th | -1.5 | asc-nba-den-det-2026-11-30-q3-neg-1pt5 (team 40) @0.41; asc-nba-den-det-2026-11-30-q3-neg- |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_TOTAL | TOTAL/THIRD_QUARTER | 91 | Will the third quarter total in DEN Nuggets vs. DET Pistons  | 57.5 | tsc-nba-den-det-2026-11-30-q3-57pt5 @0.49; tsc-nba-den-det-2026-11-30-q3-57pt5 @0.50 |
| nba | BASKETBALL_TEAM_THIRD_QUARTER_WINNER | WINNER/THIRD_QUARTER | 45 | Will the DET Pistons win the third quarter vs the DEN Nugget |  | atc-nba-den-det-2026-11-30-q3-det (team 23) @0.47; atc-nba-den-det-2026-11-30-q3-det (team |
| nba | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 266 | Will CHA Hornets score more than 108.5 points in WAS Wizards | 108.5 | tsc-nba-was-cha-2026-11-30-tt-cha-fg-108pt5 (team 16) @0.49; tsc-nba-was-cha-2026-11-30-tt |
| nba | BASKETBALL_TEAM_TOTAL_POINTS_FIRST_HALF | OTHER/UNKNOWN | 154 | Will DET Pistons score more than 53.5 points in the first ha | 53.5 | tsc-nba-den-det-2026-11-30-tt-det-fh-53pt5 (team 23) @0.49; tsc-nba-den-det-2026-11-30-tt- |
| nba | BASKETBALL_TEAM_TOTAL_POINTS_SECOND_HALF | OTHER/UNKNOWN | 70 | Will DEN Nuggets score more than 56.5 points in the second h | 56.5 | tsc-nba-den-det-2026-11-30-tt-den-sh-56pt5 (team 40) @0.45; tsc-nba-den-det-2026-11-30-tt- |
| ncaab | BASKETBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 520 | Will Georgia reach 30 points before Boston College? | 30 | atc-cbb-boscol-ga-2026-12-01-race30-ga (team 1929) @0.92; atc-cbb-boscol-ga-2026-12-01-rac |
| ncaab | BASKETBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 55 | Will Rider cover +24.5 vs UConn in the first half of Rider v | 24.5 | asc-cbb-rider-uconn-2026-11-30-fh-pos-24pt5 (team 1832) @0.47; asc-cbb-rider-uconn-2026-11 |
| ncaab | BASKETBALL_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 55 | Will the first half total in Rider vs. UConn be more than 67 | 67.5 | tsc-cbb-rider-uconn-2026-11-30-fh-67pt5 @0.42; tsc-cbb-rider-uconn-2026-11-30-fh-67pt5 @0. |
| ncaab | BASKETBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 929 | Will Rider cover +42.5 vs UConn in Rider vs. UConn? | 42.5 | asc-cbb-rider-uconn-2026-11-30-pos-42pt5 (team 1832) @0.35; asc-cbb-rider-uconn-2026-11-30 |
| ncaab | BASKETBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 944 | Will the total in Rider vs. UConn be more than 139.5? | 139.5 | tsc-cbb-rider-uconn-2026-11-30-139pt5 @0.48; tsc-cbb-rider-uconn-2026-11-30-139pt5 @0.50 |
| ncaab | BASKETBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 564 | Who will win in the upcoming basketball event Rider vs UConn |  | aec-cbb-rider-uconn-2026-11-30 (team 1832) @0.01; aec-cbb-rider-uconn-2026-11-30 (team 166 |
| ncaab | BASKETBALL_TEAM_TOTAL_POINTS | OTHER/UNKNOWN | 144 | Will Rider score more than 47.5 points in Rider vs. UConn? | 47.5 | tsc-cbb-rider-uconn-2026-11-30-tt-rider-fg-47pt5 (team 1832) @0.46; tsc-cbb-rider-uconn-20 |
| nhl | HOCKEY_GAME_OVERTIME | OTHER/UNKNOWN | 14 | Will the NHL hockey game between Hurricanes and Rangers on 2 | 0.5 | astatc-nhl-car-nyr-2026-11-30-ot (team 1495) @0.21; astatc-nhl-car-nyr-2026-11-30-ot (team |
| nhl | HOCKEY_PLAYER_ASSISTS | OTHER/UNKNOWN | 161 | Will Nick Suzuki record at least 1 assists in MTL vs UTA? | 1 | astatc-nhl-mon-uta-2026-11-30-ast-nicsuz-gte1 (team 1487) @0.51; astatc-nhl-mon-uta-2026-1 |
| nhl | HOCKEY_PLAYER_GOALS | OTHER/UNKNOWN | 204 | Will Kyle Connor record at least 1 goals in CHI vs WPG? | 1 | astatc-nhl-chi-wpg-2026-11-30-goals-kylcon-gte1 (team 1505) @0.49; astatc-nhl-chi-wpg-2026 |
| nhl | HOCKEY_PLAYER_POINTS | OTHER/UNKNOWN | 209 | Will Tommy Novak record at least 1 points in CBJ vs PIT? | 1 | astatc-nhl-cbj-pit-2026-11-30-pts-thonov-gte1 (team 1497) @0.50; astatc-nhl-cbj-pit-2026-1 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_SPREAD | SPREAD/FIRST_PERIOD | 28 | Will CAR Hurricanes cover -1.5 vs NYR Rangers in the first p | -1.5 | asc-nhl-car-nyr-2026-11-30-p1-neg-1pt5 (team 1492) @0.15; asc-nhl-car-nyr-2026-11-30-p1-ne |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_TOTAL | TOTAL/FIRST_PERIOD | 56 | Will CAR vs NYR have more than 1.5 goals in the first period | 1.5 | tsc-nhl-car-nyr-2026-11-30-p1-1pt5 @0.56; tsc-nhl-car-nyr-2026-11-30-p1-1pt5 @0.57 |
| nhl | HOCKEY_TEAM_FIRST_PERIOD_WINNER | WINNER/FIRST_PERIOD | 42 | Will CAR Hurricanes win the first period of CAR vs NYR? |  | atc-nhl-car-nyr-2026-11-30-p1-car (team 1492) @0.38; atc-nhl-car-nyr-2026-11-30-p1-car (te |
| nhl | HOCKEY_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 84 | Will the CAR Hurricanes cover -1.5 vs the NYR Rangers in CAR | -1.5 | asc-nhl-car-nyr-2026-11-30-neg-1pt5 (team 1492) @0.41; asc-nhl-car-nyr-2026-11-30-neg-1pt5 |
| nhl | HOCKEY_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 112 | Will the total in CAR vs NYR be more than 6.5? | 6.5 | tsc-nhl-car-nyr-2026-11-30-6pt5 @0.46; tsc-nhl-car-nyr-2026-11-30-6pt5 @0.47 |
| nhl | HOCKEY_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 33 | Who will win in the upcoming hockey event CAR Hurricanes vs  |  | aec-nhl-car-nyr-2026-11-30 (team 1492) @0.64; aec-nhl-car-nyr-2026-11-30 (team 1495) @0.65 |
| nhl | HOCKEY_TEAM_REGULATION_WINNER | WINNER/REGULATION | 42 | Will CAR Hurricanes lead after regulation of CAR vs NYR? |  | atc-nhl-car-nyr-2026-11-30-reg-car (team 1492) @0.57; atc-nhl-car-nyr-2026-11-30-reg-car ( |
| nhl | HOCKEY_TEAM_SAVES | OTHER/UNKNOWN | 50 | Will NYR Rangers record 23 or more saves in CAR vs NYR? | 23 | astatc-nhl-car-nyr-2026-11-30-saves-nyr-gte23 (team 1495) @0.66; astatc-nhl-car-nyr-2026-1 |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_SPREAD | SPREAD/SECOND_PERIOD | 28 | Will CAR Hurricanes cover -1.5 vs NYR Rangers in the second  | -1.5 | asc-nhl-car-nyr-2026-11-30-p2-neg-1pt5 (team 1492) @0.14; asc-nhl-car-nyr-2026-11-30-p2-ne |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_TOTAL | TOTAL/SECOND_PERIOD | 56 | Will CAR vs NYR have more than 1.5 goals in the second perio | 1.5 | tsc-nhl-car-nyr-2026-11-30-p2-1pt5 @0.60; tsc-nhl-car-nyr-2026-11-30-p2-1pt5 @0.61 |
| nhl | HOCKEY_TEAM_SECOND_PERIOD_WINNER | WINNER/SECOND_PERIOD | 42 | Will CAR Hurricanes win the second period of CAR vs NYR? |  | atc-nhl-car-nyr-2026-11-30-p2-car (team 1492) @0.41; atc-nhl-car-nyr-2026-11-30-p2-car (te |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_SPREAD | SPREAD/THIRD_PERIOD | 28 | Will CAR Hurricanes cover -1.5 vs NYR Rangers in the third p | -1.5 | asc-nhl-car-nyr-2026-11-30-p3-neg-1pt5 (team 1492) @0.22; asc-nhl-car-nyr-2026-11-30-p3-ne |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_TOTAL | TOTAL/THIRD_PERIOD | 56 | Will CAR vs NYR have more than 2.5 goals in the third period | 2.5 | tsc-nhl-car-nyr-2026-11-30-p3-2pt5 @0.37; tsc-nhl-car-nyr-2026-11-30-p3-2pt5 @0.38 |
| nhl | HOCKEY_TEAM_THIRD_PERIOD_WINNER | WINNER/THIRD_PERIOD | 42 | Will CAR Hurricanes win the third period of CAR vs NYR? |  | atc-nhl-car-nyr-2026-11-30-p3-car (team 1492) @0.45; atc-nhl-car-nyr-2026-11-30-p3-car (te |
| nhl | HOCKEY_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 168 | Will NYR Rangers score more than 2.5 goals in CAR vs NYR? | 2.5 | tsc-nhl-car-nyr-2026-11-30-tt-nyr-2pt5 (team 1495) @0.49; tsc-nhl-car-nyr-2026-11-30-tt-ny |
| nfl | FOOTBALL_GAME_DOUBLE_RESULT | OTHER/UNKNOWN | 9 | Halftime / Full Time: CAR 1H / CAR Game |  | astatc-nfl-car-tb-2026-11-30-htft-away-away @0.23; astatc-nfl-car-tb-2026-11-30-htft-away- |
| nfl | FOOTBALL_GAME_EXACT_MARGIN | OTHER/UNKNOWN | 7 | Exact Margin of Victory: CAR Panthers by 15+ |  | astatc-nfl-car-tb-2026-11-30-margin-long-15-plus @0.06; astatc-nfl-car-tb-2026-11-30-margi |
| nfl | FOOTBALL_GAME_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 11 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 21.5 | tsc-nfl-car-tb-2026-11-30-1h-21pt5 @0.48; tsc-nfl-car-tb-2026-11-30-1h-21pt5 @0.49 |
| nfl | FOOTBALL_GAME_FIRST_QUARTER_TOTAL | TOTAL/FIRST_QUARTER | 15 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 7.5 | tsc-nfl-car-tb-2026-11-30-1q-7pt5 @0.47; tsc-nfl-car-tb-2026-11-30-1q-7pt5 @0.48 |
| nfl | FOOTBALL_GAME_FIRST_SCORE | OTHER/UNKNOWN | 3 | First Team to Score Points: Carolina Panthers |  | astatc-nfl-car-tb-2026-11-30-fs-car (team 52) @0.52; astatc-nfl-car-tb-2026-11-30-fs-car ( |
| nfl | FOOTBALL_GAME_FIRST_TOUCHDOWN | OTHER/UNKNOWN | 3 | First Team to Score a Touchdown: Carolina Panthers |  | astatc-nfl-car-tb-2026-11-30-ftd-car (team 52) @0.41; astatc-nfl-car-tb-2026-11-30-ftd-car |
| nfl | FOOTBALL_GAME_FOURTH_QUARTER_TOTAL | TOTAL/FOURTH_QUARTER | 15 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 12.5 | tsc-nfl-car-tb-2026-11-30-4q-12pt5 @0.51; tsc-nfl-car-tb-2026-11-30-4q-12pt5 @0.52 |
| nfl | FOOTBALL_GAME_OVERTIME | OTHER/UNKNOWN | 1 | Overtime?: Over 0.5 | 0.5 | astatc-nfl-car-tb-2026-11-30-ot-0pt5 @0.06; astatc-nfl-car-tb-2026-11-30-ot-0pt5 @0.07 |
| nfl | FOOTBALL_GAME_RACE_TO_POINTS | OTHER/UNKNOWN | 15 | Race to 14 Points: Carolina Panthers | 14 | astatc-nfl-car-tb-2026-11-30-race14-car (team 52) @0.40; astatc-nfl-car-tb-2026-11-30-race |
| nfl | FOOTBALL_GAME_SAFETY | OTHER/UNKNOWN | 1 | Will there be a Safety?: Over 0.5 | 0.5 | astatc-nfl-car-tb-2026-11-30-safety-0pt5 @0.05; astatc-nfl-car-tb-2026-11-30-safety-0pt5 @ |
| nfl | FOOTBALL_GAME_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 11 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 21.5 | tsc-nfl-car-tb-2026-11-30-2h-21pt5 @0.49; tsc-nfl-car-tb-2026-11-30-2h-21pt5 @0.50 |
| nfl | FOOTBALL_GAME_SECOND_QUARTER_TOTAL | TOTAL/SECOND_QUARTER | 15 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 13.5 | tsc-nfl-car-tb-2026-11-30-2q-13pt5 @0.46; tsc-nfl-car-tb-2026-11-30-2q-13pt5 @0.47 |
| nfl | FOOTBALL_GAME_THIRD_QUARTER_TOTAL | TOTAL/THIRD_QUARTER | 15 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 9.5 | tsc-nfl-car-tb-2026-11-30-3q-9pt5 @0.49; tsc-nfl-car-tb-2026-11-30-3q-9pt5 @0.50 |
| nfl | FOOTBALL_GAME_TOTAL_DEFENSIVE_SPECIAL_TEAMS_TOUCHDOWNS | OTHER/UNKNOWN | 1 | Total Defensive/Special Teams Touchdowns: Over 0.5 | 0.5 | astatc-nfl-car-tb-2026-11-30-dstd-0pt5 @0.22; astatc-nfl-car-tb-2026-11-30-dstd-0pt5 @0.23 |
| nfl | FOOTBALL_GAME_TOTAL_TWO_POINT_CONVERSIONS | OTHER/UNKNOWN | 1 | Total Successful Two-Point Conversions: Over 0.5 | 0.5 | astatc-nfl-car-tb-2026-11-30-2pc-0pt5 @0.13; astatc-nfl-car-tb-2026-11-30-2pc-0pt5 @0.14 |
| nfl | FOOTBALL_PLAYER_FANTASY_POINTS_PPR | OTHER/UNKNOWN | 10 | Will Baker Mayfield record 15+ fantasy points (PPR scoring)? | 15 | astatc-nfl-car-tb-2026-11-30-fpts-bakmay-gte15 (team 77) @0.46; astatc-nfl-car-tb-2026-11- |
| nfl | FOOTBALL_PLAYER_FIRST_TOUCHDOWN | OTHER/UNKNOWN | 22 | Will Baker Mayfield score the first touchdown? |  | astatc-nfl-car-tb-2026-11-30-firsttd-bakmay (team 77) @0.03; astatc-nfl-car-tb-2026-11-30- |
| nfl | FOOTBALL_PLAYER_INTERCEPTIONS_THROWN | OTHER/UNKNOWN | 4 | Will Baker Mayfield throw 1+ interceptions? | 1 | astatc-nfl-car-tb-2026-11-30-int-bakmay-gte1 (team 77) @0.47; astatc-nfl-car-tb-2026-11-30 |
| nfl | FOOTBALL_PLAYER_LONGEST_RECEPTION | OTHER/UNKNOWN | 3 | Will Emeka Egbuka record 15+ longest reception? | 15 | astatc-nfl-car-tb-2026-11-30-lrec-emeegb-gte15 (team 77) @0.54; astatc-nfl-car-tb-2026-11- |
| nfl | FOOTBALL_PLAYER_MOST_PASSING_YARDS | OTHER/UNKNOWN | 2 | Will Baker Mayfield record the most passing yards? |  | astatc-nfl-car-tb-2026-11-30-mpyd-bakmay (team 77) @0.01; astatc-nfl-car-tb-2026-11-30-mpy |
| nfl | FOOTBALL_PLAYER_PASSING_ATTEMPTS | OTHER/UNKNOWN | 6 | Will Baker Mayfield record 24+ passing attempts? | 24 | astatc-nfl-car-tb-2026-11-30-patt-bakmay-gte24 (team 77) @0.78; astatc-nfl-car-tb-2026-11- |
| nfl | FOOTBALL_PLAYER_PASSING_COMPLETIONS | OTHER/UNKNOWN | 6 | Will Baker Mayfield record 16+ passing completions? | 16 | astatc-nfl-car-tb-2026-11-30-pcmp-bakmay-gte16 (team 77) @0.70; astatc-nfl-car-tb-2026-11- |
| nfl | FOOTBALL_PLAYER_PASSING_TOUCHDOWNS | OTHER/UNKNOWN | 8 | Will Baker Mayfield record 1+ passing touchdowns? | 1 | astatc-nfl-car-tb-2026-11-30-ptd-bakmay-gte1 (team 77) @0.78; astatc-nfl-car-tb-2026-11-30 |
| nfl | FOOTBALL_PLAYER_PASSING_YARDS | OTHER/UNKNOWN | 18 | Will Baker Mayfield record 100+ passing yards? | 100 | astatc-nfl-car-tb-2026-11-30-pyd-bakmay-gte100 (team 77) @0.98; astatc-nfl-car-tb-2026-11- |
| nfl | FOOTBALL_PLAYER_RECEIVING_YARDS | OTHER/UNKNOWN | 94 | Will Bucky Irving record 10+ receiving yards? | 10 | astatc-nfl-car-tb-2026-11-30-recyd-bucirv-gte10 (team 77) @0.67; astatc-nfl-car-tb-2026-11 |
| nfl | FOOTBALL_PLAYER_RECEPTIONS | OTHER/UNKNOWN | 61 | Will Emeka Egbuka record 4+ receptions? | 4 | astatc-nfl-car-tb-2026-11-30-rec-emeegb-gte4 (team 77) @0.49; astatc-nfl-car-tb-2026-11-30 |
| nfl | FOOTBALL_PLAYER_RUSHING_ATTEMPTS | OTHER/UNKNOWN | 6 | Will Bucky Irving record 16+ rushing attempts? | 16 | astatc-nfl-car-tb-2026-11-30-ratt-bucirv-gte16 (team 77) @0.71; astatc-nfl-car-tb-2026-11- |
| nfl | FOOTBALL_PLAYER_RUSHING_YARDS | OTHER/UNKNOWN | 35 | Will Baker Mayfield record 10+ rushing yards? | 10 | astatc-nfl-car-tb-2026-11-30-ryd-bakmay-gte10 (team 77) @0.66; astatc-nfl-car-tb-2026-11-3 |
| nfl | FOOTBALL_PLAYER_SCRIMMAGE_YARDS | OTHER/UNKNOWN | 6 | Will Bucky Irving record 100+ scrimmage yards? | 100 | astatc-nfl-car-tb-2026-11-30-scrim-bucirv-gte100 (team 77) @0.55; astatc-nfl-car-tb-2026-1 |
| nfl | FOOTBALL_PLAYER_TEAM_FIRST_TOUCHDOWN | OTHER/UNKNOWN | 23 | Will Brycen Tremayne score the first Carolina Panthers touch |  | astatc-nfl-car-tb-2026-11-30-tftd-car-brytre (team 52) @0.03; astatc-nfl-car-tb-2026-11-30 |
| nfl | FOOTBALL_PLAYER_TOUCHDOWNS | OTHER/UNKNOWN | 42 | Will Baker Mayfield record 1+ touchdowns? | 1 | astatc-nfl-car-tb-2026-11-30-td-bakmay-gte1 (team 77) @0.14; astatc-nfl-car-tb-2026-11-30- |
| nfl | FOOTBALL_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 31 | Will the Carolina Panthers cover 2.5 vs the Tampa Bay Buccan | 2.5 | asc-nfl-car-tb-2026-11-30-1h-pos-2pt5 (team 52) @0.49; asc-nfl-car-tb-2026-11-30-1h-pos-2p |
| nfl | FOOTBALL_TEAM_FIRST_HALF_TOTAL | TEAM_TOTAL/FIRST_HALF | 16 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 9.5 | tsc-nfl-car-tb-2026-11-30-tt1h-car-9pt5 (team 52) @0.54; tsc-nfl-car-tb-2026-11-30-tt1h-ca |
| nfl | FOOTBALL_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 3 | Will Carolina Panthers win the first half? |  | atc-nfl-car-tb-2026-11-30-winner-1h-car (team 52) @0.37; atc-nfl-car-tb-2026-11-30-winner- |
| nfl | FOOTBALL_TEAM_FIRST_QUARTER_SPREAD | SPREAD/FIRST_QUARTER | 5 | Will the Carolina Panthers cover 0.5 vs the Tampa Bay Buccan | 0.5 | asc-nfl-car-tb-2026-11-30-1q-pos-0pt5 (team 52) @0.54; asc-nfl-car-tb-2026-11-30-1q-pos-0p |
| nfl | FOOTBALL_TEAM_FIRST_QUARTER_WINNER | WINNER/FIRST_QUARTER | 3 | Will Carolina Panthers win the first quarter? |  | atc-nfl-car-tb-2026-11-30-winner-1q-car (team 52) @0.32; atc-nfl-car-tb-2026-11-30-winner- |
| nfl | FOOTBALL_TEAM_FOURTH_QUARTER_SPREAD | SPREAD/FOURTH_QUARTER | 5 | Will the Carolina Panthers cover 0.5 vs the Tampa Bay Buccan | 0.5 | asc-nfl-car-tb-2026-11-30-4q-pos-0pt5 (team 52) @0.50; asc-nfl-car-tb-2026-11-30-4q-pos-0p |
| nfl | FOOTBALL_TEAM_FOURTH_QUARTER_WINNER | WINNER/FOURTH_QUARTER | 3 | Will Carolina Panthers win the fourth quarter? |  | atc-nfl-car-tb-2026-11-30-winner-4q-car (team 52) @0.38; atc-nfl-car-tb-2026-11-30-winner- |
| nfl | FOOTBALL_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 41 | Will the Carolina Panthers cover 3.5 vs the Tampa Bay Buccan | 3.5 | asc-nfl-car-tb-2026-11-30-pos-3pt5 (team 52) @0.51; asc-nfl-car-tb-2026-11-30-pos-3pt5 (te |
| nfl | FOOTBALL_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 29 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 43.5 | tsc-nfl-car-tb-2026-11-30-total-43pt5 @0.50; tsc-nfl-car-tb-2026-11-30-total-43pt5 @0.51 |
| nfl | FOOTBALL_TEAM_FULL_GAME_WINNER | WINNER/FULL_GAME | 30 | Who will win in the upcoming football event Carolina Panther |  | aec-nfl-car-tb-2026-11-30 (team 52) @0.36; aec-nfl-car-tb-2026-11-30 (team 77) @0.37 |
| nfl | FOOTBALL_TEAM_POINTS_FULL_GAME_TOTAL | TEAM_TOTAL/FULL_GAME | 34 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 20.5 | tsc-nfl-car-tb-2026-11-30-tt-car-20pt5 (team 52) @0.45; tsc-nfl-car-tb-2026-11-30-tt-car-2 |
| nfl | FOOTBALL_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 31 | Will the Carolina Panthers cover 0.5 vs the Tampa Bay Buccan | 0.5 | asc-nfl-car-tb-2026-11-30-2h-pos-0pt5 (team 52) @0.49; asc-nfl-car-tb-2026-11-30-2h-pos-0p |
| nfl | FOOTBALL_TEAM_SECOND_HALF_TOTAL | TEAM_TOTAL/SECOND_HALF | 16 | Will the total in CAR Panthers vs. TB Buccaneers be more tha | 9.5 | tsc-nfl-car-tb-2026-11-30-tt2h-car-9pt5 (team 52) @0.55; tsc-nfl-car-tb-2026-11-30-tt2h-ca |
| nfl | FOOTBALL_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 3 | Will Carolina Panthers win the second half? |  | atc-nfl-car-tb-2026-11-30-winner-2h-car (team 52) @0.39; atc-nfl-car-tb-2026-11-30-winner- |
| nfl | FOOTBALL_TEAM_SECOND_QUARTER_SPREAD | SPREAD/SECOND_QUARTER | 5 | Will the Carolina Panthers cover 0.5 vs the Tampa Bay Buccan | 0.5 | asc-nfl-car-tb-2026-11-30-2q-pos-0pt5 (team 52) @0.51; asc-nfl-car-tb-2026-11-30-2q-pos-0p |
| nfl | FOOTBALL_TEAM_SECOND_QUARTER_WINNER | WINNER/SECOND_QUARTER | 3 | Will Carolina Panthers win the second quarter? |  | atc-nfl-car-tb-2026-11-30-winner-2q-car (team 52) @0.36; atc-nfl-car-tb-2026-11-30-winner- |
| nfl | FOOTBALL_TEAM_THIRD_QUARTER_SPREAD | SPREAD/THIRD_QUARTER | 5 | Will the Carolina Panthers cover 0.5 vs the Tampa Bay Buccan | 0.5 | asc-nfl-car-tb-2026-11-30-3q-pos-0pt5 (team 52) @0.57; asc-nfl-car-tb-2026-11-30-3q-pos-0p |
| nfl | FOOTBALL_TEAM_THIRD_QUARTER_WINNER | WINNER/THIRD_QUARTER | 3 | Will Carolina Panthers win the third quarter? |  | atc-nfl-car-tb-2026-11-30-winner-3q-car (team 52) @0.36; atc-nfl-car-tb-2026-11-30-winner- |
| nfl | FOOTBALL_TEAM_TOTAL_FIELD_GOALS_MADE | OTHER/UNKNOWN | 6 | Team Total Field Goals Made: Over 0.5 | 0.5 | astatc-nfl-car-tb-2026-11-30-tfg-car-0pt5 (team 52) @0.82; astatc-nfl-car-tb-2026-11-30-tf |
| nfl | FOOTBALL_TEAM_TOTAL_OFFENSIVE_YARDS | OTHER/UNKNOWN | 6 | Team Total Offensive Yards: Over 250.5 | 250.5 | astatc-nfl-car-tb-2026-11-30-toyd-car-250pt5 (team 52) @0.93; astatc-nfl-car-tb-2026-11-30 |
| nfl | FOOTBALL_TEAM_TOTAL_TOUCHDOWNS | OTHER/UNKNOWN | 6 | Team Total Touchdowns: Over 1.5 | 1.5 | astatc-nfl-car-tb-2026-11-30-ttds-car-1pt5 (team 52) @0.70; astatc-nfl-car-tb-2026-11-30-t |
| cs2 | ESPORTS_GAME_PLAYER_KILLS_1 | OTHER/UNKNOWN | 30 | Will KaiR0N record 16 or more kills in Map 1 of Nemiga vs. M | 16 | astatc-cs2-nemi-mibr-2026-12-01-g1-k-kair0n-gte16 (team 7704); astatc-cs2-nemi-mibr-2026-1 |
| cs2 | ESPORTS_GAME_PLAYER_KILLS_2 | OTHER/UNKNOWN | 30 | Will insani record 16 or more kills in Map 2 of Nemiga vs. M | 16 | astatc-cs2-nemi-mibr-2026-12-01-g2-k-insani-gte16 (team 5174); astatc-cs2-nemi-mibr-2026-1 |
| cs2 | ESPORTS_MAP_WINNER_1 | WINNER/MAP_1 | 10 | Will Nemiga win Map 1 vs MIBR? |  | astatc-cs2-nemi-mibr-2026-12-01-map1 (team 7704) @0.45; astatc-cs2-nemi-mibr-2026-12-01-ma |
| cs2 | ESPORTS_MAP_WINNER_2 | WINNER/MAP_2 | 10 | Will Nemiga win Map 2 vs MIBR? |  | astatc-cs2-nemi-mibr-2026-12-01-map2 (team 7704) @0.53; astatc-cs2-nemi-mibr-2026-12-01-ma |
| cs2 | ESPORTS_MATCH_WINNER | WINNER/MATCH | 16 | Who will win in the upcoming esports event Nemiga vs MIBR sc |  | aec-cs2-nemi-mibr-2026-12-01 (team 7704) @0.54; aec-cs2-nemi-mibr-2026-12-01 (team 5174) @ |
| cs2 | ESPORTS_PLAYER_KILLS | OTHER/UNKNOWN | 30 | Will insani record 32 or more kills in Maps 1 and 2 of Nemig | 32 | astatc-cs2-nemi-mibr-2026-12-01-k-insani-gte32 (team 5174); astatc-cs2-nemi-mibr-2026-12-0 |
| cs2 | ESPORTS_SERIES_MAP_HANDICAP | SPREAD/SERIES | 7 | Will the Nemiga cover -1.5 vs the MIBR in Nemiga vs. MIBR? | -1.5 | asc-cs2-nemi-mibr-2026-12-01-hcap-neg-1pt5 (team 7704) @0.28; asc-cs2-nemi-mibr-2026-12-01 |
| cs2 | ESPORTS_SERIES_TOTAL_MAPS | TOTAL/SERIES | 7 | Will the total in Nemiga vs. MIBR be more than 2.5? | 2.5 | tsc-cs2-nemi-mibr-2026-12-01-tot-2pt5 @0.45; tsc-cs2-nemi-mibr-2026-12-01-tot-2pt5 @0.48 |
| epl | SOCCER_GAME_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the match between Coventry City FC  | 1 | astatc-epl-cov-ips-2026-12-01-btts @0.61; astatc-epl-cov-ips-2026-12-01-btts @0.62 |
| epl | SOCCER_GAME_EXACT_SCORE | OTHER/UNKNOWN | 16 | Will COV vs IPS finish IPS wins 1-0? |  | atc-epl-cov-ips-2026-12-01-exact-score-0-1 @0.06; atc-epl-cov-ips-2026-12-01-exact-score-0 |
| epl | SOCCER_GAME_FIRST_HALF_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the first half between Coventry Cit | 1 | astatc-epl-cov-ips-2026-12-01-fh-btts @0.23; astatc-epl-cov-ips-2026-12-01-fh-btts @0.24 |
| epl | SOCCER_GAME_FIRST_HALF_EXACT_SCORE | OTHER/UNKNOWN | 9 | Will COV vs IPS be Other at halftime? |  | atc-epl-cov-ips-2026-12-01-fh-exact-score-other @0.97; atc-epl-cov-ips-2026-12-01-fh-exact |
| epl | SOCCER_GAME_FIRST_HALF_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 3 | Will Coventry City FC be the first to score a goal in the fi |  | astatc-epl-cov-ips-2026-12-01-fh-ftts-cov (team 9012) @0.97; astatc-epl-cov-ips-2026-12-01 |
| epl | SOCCER_GAME_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 3 | Will Coventry City FC be the first to score a goal on 2026-1 |  | astatc-epl-cov-ips-2026-12-01-ftts-cov (team 9012) @0.49; astatc-epl-cov-ips-2026-12-01-ft |
| epl | SOCCER_GAME_SECOND_HALF_BTTS | OTHER/UNKNOWN | 1 | Will both teams score in the second half between Coventry Ci | 1 | astatc-epl-cov-ips-2026-12-01-sh-btts @0.26; astatc-epl-cov-ips-2026-12-01-sh-btts @0.40 |
| epl | SOCCER_GAME_SECOND_HALF_FIRST_TEAM_TO_SCORE | OTHER/UNKNOWN | 3 | Will Ipswich Town FC be the first to score a goal in the sec |  | astatc-epl-cov-ips-2026-12-01-sh-ftts-ips (team 2715) @0.97; astatc-epl-cov-ips-2026-12-01 |
| epl | SOCCER_GAME_TOTAL_CORNERS | OTHER/UNKNOWN | 7 | Will COV vs IPS's corners be above 10.5 on Dec 1, 2026? | 10.5 | astatc-epl-cov-ips-2026-12-01-cor-all-gt10pt5 @0.31; astatc-epl-cov-ips-2026-12-01-cor-all |
| epl | SOCCER_PLAYER_GOALS | OTHER/UNKNOWN | 12 | Will Jack Rudoni record at least 1 goals in COV vs IPS? | 1 | astatc-epl-cov-ips-2026-12-01-g-epljacrud-gte1 (team 9012) @0.30; astatc-epl-cov-ips-2026- |
| epl | SOCCER_TEAM_FIRST_HALF_SPREAD | SPREAD/FIRST_HALF | 4 | Will the Coventry City FC cover -1.5 vs the Ipswich Town FC  | -1.5 | asc-epl-cov-ips-2026-12-01-fh-neg-1pt5 (team 9012) @0.07; asc-epl-cov-ips-2026-12-01-fh-ne |
| epl | SOCCER_TEAM_FIRST_HALF_TOTAL | TOTAL/FIRST_HALF | 5 | Will the total in COV vs IPS be more than 1.5? | 1.5 | tsc-epl-cov-ips-2026-12-01-fh-1pt5 @0.36; tsc-epl-cov-ips-2026-12-01-fh-1pt5 @0.38 |
| epl | SOCCER_TEAM_FIRST_HALF_WINNER | WINNER/FIRST_HALF | 3 | Will Ipswich Town FC lead Coventry City FC at halftime? |  | atc-epl-cov-ips-2026-12-01-fh-ips (team 2715) @0.26; atc-epl-cov-ips-2026-12-01-fh-ips (te |
| epl | SOCCER_TEAM_FULL_GAME_SPREAD | SPREAD/FULL_GAME | 4 | Will the Coventry City FC cover -1.5 vs the Ipswich Town FC  | -1.5 | asc-epl-cov-ips-2026-12-01-neg-1pt5 (team 9012) @0.19; asc-epl-cov-ips-2026-12-01-neg-1pt5 |
| epl | SOCCER_TEAM_FULL_GAME_TOTAL | TOTAL/FULL_GAME | 6 | Will the total in COV vs IPS be more than 2.5? | 2.5 | tsc-epl-cov-ips-2026-12-01-2pt5 @0.57; tsc-epl-cov-ips-2026-12-01-2pt5 @0.58 |
| epl | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 60 | Will Coventry City FC win against Ipswich Town FC in the Pre |  | atc-epl-cov-ips-2026-12-01-cov (team 9012) @0.40; atc-epl-cov-ips-2026-12-01-cov (team 901 |
| epl | SOCCER_TEAM_SECOND_HALF_SPREAD | SPREAD/SECOND_HALF | 4 | Will the Coventry City FC cover 1.5 vs the Ipswich Town FC i | 1.5 | asc-epl-cov-ips-2026-12-01-sh-pos-1pt5 (team 9012) @0.02; asc-epl-cov-ips-2026-12-01-sh-po |
| epl | SOCCER_TEAM_SECOND_HALF_TOTAL | TOTAL/SECOND_HALF | 5 | Will the total in COV vs IPS be more than 1.5? | 1.5 | tsc-epl-cov-ips-2026-12-01-sh-1pt5 @0.45; tsc-epl-cov-ips-2026-12-01-sh-1pt5 @0.56 |
| epl | SOCCER_TEAM_SECOND_HALF_WINNER | WINNER/SECOND_HALF | 3 | Will Ipswich Town FC win the second half against Coventry Ci |  | atc-epl-cov-ips-2026-12-01-sh-ips (team 2715) @0.02; atc-epl-cov-ips-2026-12-01-sh-ips (te |
| epl | SOCCER_TEAM_TOTAL_GOALS | OTHER/UNKNOWN | 6 | Will Ipswich Town FC score more than 2.5 goals in 90 minutes | 2.5 | tsc-epl-cov-ips-2026-12-01-ttg-ips-2pt5 (team 2715) @0.16; tsc-epl-cov-ips-2026-12-01-ttg- |
| epl | SOCCER_TEAM_TOTAL_GOALS_FIRST_HALF | OTHER/UNKNOWN | 4 | Will Ipswich Town FC score more than 1.5 goals in the first  | 1.5 | tsc-epl-cov-ips-2026-12-01-ttg-fh-ips-1pt5 (team 2715) @0.01; tsc-epl-cov-ips-2026-12-01-t |
| laliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 39 | Will RCD Espanyol de Barcelona win against Getafe CF in the  |  | atc-lal-esp-get-2026-11-30-esp (team 3450) @0.28; atc-lal-esp-get-2026-11-30-esp (team 345 |
| bundesliga | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 27 | Will FC Bayern Munchen win against SC Paderborn 07 in the Bu |  | atc-bun-fcb-scp-2026-12-04-fcb (team 3409) @0.81; atc-bun-fcb-scp-2026-12-04-fcb (team 340 |
| seriea | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 33 | Will Cagliari Calcio win against AC Milan in the Serie A mat |  | atc-sea-cag-mil-2026-11-30-cag (team 3434) @0.01; atc-sea-cag-mil-2026-11-30-cag (team 343 |
| ligue1 | SOCCER_TEAM_FULL_TIME_WINNER | WINNER/FULL_TIME | 27 | Will Toulouse FC win against Paris Saint-Germain FC in the L |  | atc-lg1-tou-psg-2026-12-04-tou (team 25611) @0.15; atc-lg1-tou-psg-2026-12-04-tou (team 25 |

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
| maur | Mauritius Open | True |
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
| heroworl | Hero World Challenge | True |
| masttour | Masters Tournament | True |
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
